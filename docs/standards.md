# Trusted Claims -- Standard de developpement

> Version 1.0 -- Production-ready, Databricks Free Edition, Unity Catalog, Architecture Medallion

---

## Table des matieres

1. [Principes generaux](#1--principes-generaux)
2. [Conventions de nommage](#2--conventions-de-nommage)
3. [Architecture Medallion](#3--architecture-medallion)
4. [Qualite des donnees](#4--qualite-des-donnees)
5. [Code](#5--code)
6. [Gouvernance UC](#6--gouvernance-uc)
7. [Asset Bundles](#7--asset-bundles)
8. [Documentation & Workflow](#8--documentation--workflow)

---

## S1 -- Principes generaux

| #  | Principe             | Regle                                                                                              |
|----|----------------------|----------------------------------------------------------------------------------------------------|
| 1  | Production Ready     | Tout code merge sur `main` est deployable en prod sans modification                                |
| 2  | UC First             | Toute donnee dans Unity Catalog. Aucun HMS, aucun DBFS racine                                     |
| 3  | IaC                  | Schemas, jobs, clusters declares dans les bundles. Zero ressource manuelle                         |
| 4  | Idempotence          | Toute ecriture est rejouable sans doublon (MERGE ou overwrite atomique)                            |
| 5  | Observabilite        | Logging JSON structure avec `pipeline_run_id` sur chaque notebook/module                           |
| 6  | Secret management    | Zero credential hardcode. Databricks Secrets uniquement                                            |
| 7  | Qualite du code      | Black + Ruff + mypy + pyproject.toml centralise. Lint obligatoire en CI                            |
| 8  | Tests                | Tests unitaires sur `src/` uniquement (pas les notebooks). Pytest                                  |
| 9  | Alerting deux couches| Couche 1 : `email_notifications` natif Databricks. Couche 2 : `post_notify_sla` run_if: ALL_DONE  |

---

## S2 -- Conventions de nommage

### Schemas Unity Catalog

```
{domain}_{layer}
```

| Domaine   | Bronze            | Silver            | Gold            |
|-----------|-------------------|-------------------|-----------------|
| claims    | `claims_bronze`   | `claims_silver`   | `claims_gold`   |
| policies  | `policies_bronze` | `policies_silver` | `policies_gold` |
| customers | `customers_bronze`| `customers_silver`| `customers_gold`|

> Regle : toujours `{domain}_{layer}`, jamais `{layer}_{domain}`.

### Jobs & Pipelines

| Ressource             | Pattern                           | Exemple prod                    |
|-----------------------|-----------------------------------|---------------------------------|
| Job classique         | `${var.env}_{domain}_pipeline`    | `prod_claims_pipeline`          |
| Pipeline DLT          | `${var.env}_{domain}_dlt`         | `prod_claims_dlt`               |
| Workflow orchestration| `${var.env}_{domain}_orchestration`| `prod_claims_orchestration`    |
| Job maintenance       | `${var.env}_maintenance_pipeline` | `prod_maintenance_pipeline`     |

> `${var.env}` est toujours injecte par la target bundle -- jamais hardcode dans le YAML.

### Regle de decision : un job ou plusieurs ?

Utiliser un seul job multi-tasks quand les trois conditions sont reunies :
- Schedule commun (meme declencheur)
- SLA partage (meme deadline de notification)
- Owner identique (meme equipe responsable)

Sinon : jobs separes.

### Structure DAG standard (job classique)

```
pre_check_source
      |
pre_validate_infra
      |
[bronze_ingest / silver_transform / gold_aggregate]   <- taches metier
      |
gate_validate_counts
      |
post_notify_sla   <- run_if: ALL_DONE
```

| Phase  | Task type    | max_retries | Role                               |
|--------|--------------|-------------|------------------------------------|
| pre    | notebook     | 2           | Verifications avant ecriture       |
| gate   | notebook     | 0           | Controle qualite bloquant          |
| post   | notebook     | 0           | Notification SLA (toujours lancee) |
| metier | notebook/DLT | 1-2         | Transformation donnees             |

### Niveaux d'alerting

| Niveau | Declencheur                      | Action                  |
|--------|----------------------------------|-------------------------|
| P1     | Echec gate ou job prod           | Email immediat + on-call|
| P2     | SLA manque (post_notify_sla)     | Email equipe data       |
| P3     | Warning qualite (counts degrade) | Email monitoring        |

### Regle DLT Phase 4+

En pipeline DLT, `@dlt.expect_or_fail` remplace les gate tasks du DAG.
Les gate tasks classiques ne s'appliquent qu'aux jobs non-DLT.

---

## S3 -- Architecture Medallion

### Format de stockage

- Delta obligatoire sur toutes les couches (Bronze, Silver, Gold)
- Aucun Parquet natif, aucun CSV en table managee

### Modes d'ecriture par couche

| Couche | Mode             | Justification                        |
|--------|------------------|--------------------------------------|
| Bronze | `append`         | Preservation de l'historique brut    |
| Silver | `MERGE` (upsert) | Idempotence sur cle metier           |
| Gold   | `overwrite`      | Snapshot calcule, rechargeable       |

### Auto Loader -- regle de checkpoint

```python
# CORRECT -- checkpoint dans UC Volume persistant
checkpoint_path = "/Volumes/main/claims_bronze/checkpoints/raw_claims"

spark.readStream.format("cloudFiles") \
    .option("cloudFiles.format", "json") \
    .option("checkpointLocation", checkpoint_path) \
    .load(source_path)
```

> INTERDIT : checkpoint dans `/tmp/` (perte au restart du cluster).

### Lecture de streams

| Cas d'usage                                      | API a utiliser                        |
|--------------------------------------------------|---------------------------------------|
| Source externe (fichiers, S3, ADLS)              | `spark.readStream.format("cloudFiles")`|
| Lire une autre table DLT dans le meme pipeline   | `dlt.read_stream()`                   |

> `dlt.read_stream()` uniquement pour les tables DLT-to-DLT. Ne jamais l'utiliser sur des sources externes.

### Maintenance

- VACUUM : job dedie `${var.env}_maintenance_pipeline` -- hebdomadaire, jamais dans le pipeline data
- OPTIMIZE / ZORDER : apres chaque ecriture Gold, dans la task Gold elle-meme

---

## S4 -- Qualite des donnees

### Equation de parite Bronze -> Silver

```
input_count == output_count + quarantine_count
```

Cette verification est bloquante (gate task ou `@dlt.expect_or_fail`).

### Silver -> Gold

Controles statistiques uniquement (pas de count parity) :
- Distribution des montants (p50, p95, p99)
- Taux de nullite par colonne critique
- Cardinalite des cles de dimension

### Table quarantine

Chaque couche Bronze -> Silver expose une table `*_quarantine` :

| Colonne              | Type      | Description                             |
|----------------------|-----------|-----------------------------------------|
| `rejection_reason`   | STRING    | Regle de validation echouee             |
| `rejected_at`        | TIMESTAMP | Horodatage du rejet                     |
| `pipeline_run_id`    | STRING    | ID du run Databricks                    |
| `source_file`        | STRING    | Fichier source d'origine                |
| *(colonnes originales)* | --     | Toutes les colonnes de la ligne rejetee |

---

## S5 -- Code

### Imports

```python
# CORRECT
from trusted_claims.claims.bronze import ingest
from trusted_claims.common.checks import validate_counts

# INTERDIT
# %run ../utils/helpers        <- jamais %run
# import sys; sys.path.append  <- jamais sys.path manuel
```

Tout import vient de `src/trusted_claims/`. Le package est installe sur le cluster.

### pyproject.toml -- configuration centralisee

Tout est dans `pyproject.toml` (PEP 517/621) :
- Metadonnees du package
- Dependances (Black, Ruff, mypy, pytest)
- Configuration Black, Ruff, mypy, pytest

Pas de `setup.py`, `setup.cfg`, `.flake8`, `mypy.ini` separes.

### Installation sur cluster

| Phase                   | Methode                                                              |
|-------------------------|----------------------------------------------------------------------|
| Phase 2 (dev notebook)  | `%pip install -e .` en premiere cellule                              |
| Phase 3+ (production)   | Wheel dans UC Volume + declare comme `library` dans le bundle        |

### Logging structure

```python
import logging
import json

logger = logging.getLogger(__name__)


def log_event(event: str, pipeline_run_id: str, **kwargs) -> None:
    logger.info(json.dumps({
        "event": event,
        "pipeline_run_id": pipeline_run_id,
        **kwargs,
    }))
```

Chaque log contient au minimum `event` et `pipeline_run_id`.

### Structure des sources

```
src/
  trusted_claims/
    __init__.py
    common/
      __init__.py
      checks.py         # fonctions de validation partagees
      logging_utils.py
      tags.py
    claims/
      __init__.py
      bronze/
        __init__.py
        ingest.py
      silver/
        __init__.py
        transform.py
      gold/
        __init__.py
        aggregate.py
    policies/
      __init__.py
      bronze/ silver/ gold/
    customers/
      __init__.py
      bronze/ silver/ gold/
```

### Signatures checks.py

```python
def check_source(source_path: str, pipeline_run_id: str) -> bool:
    """Verifie que la source est accessible et non vide."""

def validate_infra(catalog: str, schemas: list[str], pipeline_run_id: str) -> bool:
    """Verifie que les schemas UC et volumes existent."""

def validate_counts(
    input_count: int,
    output_count: int,
    quarantine_count: int,
    pipeline_run_id: str,
    tolerance: float = 0.0,
) -> bool:
    """Verifie l'equation input == output + quarantine."""

def validate_gold_quality(
    df,
    critical_columns: list[str],
    pipeline_run_id: str,
    max_null_rate: float = 0.01,
) -> bool:
    """Controles statistiques Silver -> Gold."""

def validate_dlt_output(table_name: str, pipeline_run_id: str) -> bool:
    """Verifie qu'une table DLT a bien ete ecrite."""

def notify_sla(
    job_name: str,
    status: str,
    pipeline_run_id: str,
    details: dict | None = None,
) -> None:
    """Notification SLA -- appelee depuis post_notify_sla (run_if: ALL_DONE)."""
```

---

## S6 -- Gouvernance UC

### Tags & Comments

Les deux mecanismes sont complementaires et obligatoires :

```python
# Tags programmatiques
apply_uc_tags(
    catalog="main",
    schema="claims_gold",
    table="fact_claims",
    tags={"domain": "claims", "layer": "gold", "owner": "data-team", "pii": "false"},
)
```

```sql
-- Comments SQL (documentation humaine)
COMMENT ON TABLE main.claims_gold.fact_claims IS
  'Table de faits claims agreges quotidiennement. Owner: data-team.';

COMMENT ON COLUMN main.claims_gold.fact_claims.claim_amount IS
  'Montant du sinistre en euros HT.';
```

### Least-Privilege

| Role                       | Permissions                                             |
|----------------------------|---------------------------------------------------------|
| Pipeline service principal | `USE CATALOG`, `USE SCHEMA`, `READ/WRITE` sur ses schemas uniquement |
| Analyste                   | `SELECT` sur Gold uniquement                            |
| Admin                      | Full sur catalog `main`                                 |

> Row-Level Security (RLS) : Phase 8.

---

## S7 -- Asset Bundles

### Regles absolues

1. `${var.env}` toujours injecte par la target -- jamais hardcode dans le YAML
2. `bundle deploy -t prod` toujours explicite -- jamais `bundle deploy` sans `-t`
3. `email_notifications` obligatoire dans chaque job
4. Job clusters ephemeres -- pas de clusters interactifs dans les jobs
5. DBR LTS -- toujours une version LTS (ex: `15.4.x-scala2.12`)

### Structure des ressources

```
resources/
  schemas.yml               # Schemas UC = infrastructure IaC
  jobs/
    claims_pipeline.yml
    maintenance_pipeline.yml
  pipelines/
    claims_dlt.yml          # Phase 4+
```

### Schemas UC dans le bundle

```yaml
# resources/schemas.yml
resources:
  schemas:
    claims_bronze:
      name: claims_bronze
      catalog_name: main
      comment: "Bronze layer -- raw claims ingestion"
    claims_silver:
      name: claims_silver
      catalog_name: main
      comment: "Silver layer -- validated claims"
    claims_gold:
      name: claims_gold
      catalog_name: main
      comment: "Gold layer -- aggregated claims metrics"
```

### Retry policy par type de task

```yaml
# pre tasks
max_retries: 2
retry_on_timeout: true
min_retry_interval_millis: 30000

# gate tasks
max_retries: 0  # bloquant : pas de retry

# post tasks (notify_sla)
max_retries: 0
run_if: ALL_DONE  # toujours execute
```

### email_notifications standard

```yaml
email_notifications:
  on_failure:
    - data-alerts@company.com
  on_success:
    - data-monitoring@company.com
  no_alert_for_skipped_runs: true
```

### Job maintenance dedie

```yaml
# resources/jobs/maintenance_pipeline.yml
resources:
  jobs:
    maintenance_pipeline:
      name: ${var.env}_maintenance_pipeline
      schedule:
        quartz_cron_expression: "0 0 2 ? * SUN"  # Dimanche 02h00
        timezone_id: "Europe/Paris"
      tasks:
        - task_key: vacuum_claims
          notebook_task:
            notebook_path: notebooks/maintenance/vacuum_claims.py
```

> VACUUM uniquement dans ce job. Jamais dans les pipelines data.

---

## S8 -- Documentation & Workflow

### Branching strategy

```
main                              <- production, protegee
  feat/{ticket}-{description}     <- nouvelles fonctionnalites
  fix/{ticket}-{description}      <- corrections
  docs/{description}              <- documentation uniquement
  chore/{description}             <- maintenance technique
```

Merge uniquement via Pull Request avec au moins 1 reviewer.

### CI/CD (Phase 6+)

| Etape      | Declencheur    | Actions                                              |
|------------|----------------|------------------------------------------------------|
| Validate   | PR ouverte     | `bundle validate` + `pytest` + `ruff check` + `mypy` |
| Deploy dev | Merge sur feat | `bundle deploy -t dev`                               |
| Deploy prod| Merge sur main | `bundle deploy -t prod`                              |

### CLAUDE.md

Fichier `CLAUDE.md` a la racine du projet -- contexte LLM pour toute nouvelle session :
- Resume architecture et phases
- Decisions techniques importantes et leurs justifications
- Ce qui est en cours / bloquant
- Conventions specifiques au projet

> Maintenir `CLAUDE.md` a jour a chaque fin de session de travail significative.
