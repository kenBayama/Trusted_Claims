# Standards de développement & architecture – POC Observabilité & Data Quality

## 1. Principes généraux
- **Production Ready** : le code, la structure, la documentation et les pratiques doivent être de niveau production.
- Seules exceptions volontaires : volumes de données réduits et compute limité (contraintes Free Edition et coût).
- **Unity Catalog first** : toutes les tables, vues et volumes vivent dans Unity Catalog.
- **Infrastructure as Code** : Asset Bundles (databricks.yml) pour jobs, pipelines, permissions et monitoring.
- **Idempotence** : tous les pipelines et notebooks doivent pouvoir être réexécutés sans effet de bord indésirable.
- **Observabilité native** : lineage, tags, ownership, system tables et Lakehouse Monitoring dès la conception.

## 2. Conventions de nommage
| Élément | Convention | Exemple |
|---------|------------|---------|
| Catalogue | snake_case, court | `data_quality` |
| Schema | `{layer}_{domain}` | `bronze_claims`, `silver_claims`, `gold_claims` |
| Table | snake_case, descriptif | `claims_raw`, `claims_cleaned`, `claims_provisions` |
| Colonne | snake_case | `claim_id`, `claim_amount`, `incident_date` |
| Job / Pipeline | `{env}_{purpose}_{layer}` | `dev_ingest_claims_bronze` |
| Volume | snake_case | `landing_zone` |

## 3. Architecture Medallion (standards)
- **Bronze** : ingestion brute (as-is), schema-on-read, partitionnement par date d’ingestion si pertinent.
- **Silver** : nettoyage, déduplication, typage fort, quarantine des rejets, Expectations.
- **Gold** : agrégats métier, Data Contracts, SLA, optimisés pour la consommation (Z-ORDER, liquid clustering si pertinent).

Chaque couche doit documenter :
- Source(s)
- Transformations appliquées
- Expectations / contraintes de qualité
- Owner / tags
- SLA (surtout Gold)

## 4. Qualité des données
- Expectations (classiques ou DLT) systématiques sur les tables critiques.
- Quarantine des lignes rejetées (table dédiée + alerting).
- Pas de données silencieusement perdues.

## 5. Code
- **Approche production** : la logique métier réutilisable va dans `src/` (modules Python).
- Les notebooks dans `notebooks/` doivent rester fins : ils orchestrent et appellent le code de `src/`.
- PySpark / Spark SQL privilégié.
- Notebooks : un objectif par notebook, paramètres en widgets, logging clair.
- Commentaires en français ou anglais technique, concis.
- **Tests automatisés obligatoires (Production Ready)** :
  - Tests unitaires (pytest) pour toute logique pure dans `src/`
  - Tests d’intégration / transformation pour **toutes les couches** (Bronze, Silver, Gold)
  - Les tests doivent couvrir les règles de qualité, les rejets et les agrégats
  - Les tests doivent passer en local avant tout commit
  - Structure : `tests/` avec un fichier par domaine/couche
- Structure cible :
  ```
  src/trusted_claims/     # logique métier
  notebooks/              # points d’entrée fins
  tests/                  # tests unitaires + intégration (toutes couches)
  ```

## 6. Gouvernance Unity Catalog
- Tags obligatoires : `owner`, `domain`, `layer`, `sensitivity`, `sla`.
- Ownership explicite sur les tables Gold.
- Privilèges least-privilege (voir Phase 8).

## 7. Asset Bundles
- Un seul `databricks.yml` à la racine.
- Séparation claire : `resources/jobs/`, `resources/pipelines/`, etc.
- Variables d’environnement pour catalog, warehouse, etc.

## 8. Documentation
- Chaque décision architecturale significative → ADR dans `docs/adr/`.
- Data Contracts formalisés en Markdown + éventuellement YAML.
- README toujours à jour.

---
*Standards applicables dès la Phase 1. À enrichir au fil des phases.*
