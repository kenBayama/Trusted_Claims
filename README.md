# Trusted Claims – Observabilité des Sinistres (Banque-Assurance)

**Cas d’usage métier** : Fiabilité des données de sinistres et de provisionnement.

Les équipes Finance, Risque et Conformité ont besoin de chiffres de sinistres fiables, traçables et à jour pour :
- Le provisionnement technique
- Le reporting réglementaire
- La détection d’anomalies et la maîtrise du risque

Aujourd’hui, les problèmes de qualité (doublons, données incomplètes, retards) sont découverts trop tard, ce qui génère du stress en audit, des provisions incorrectes et des décisions tardives.

**Objectif du projet** : Construire une plateforme Databricks **Production Ready** pour la qualité, l’observabilité et la traçabilité des données de sinistres (Banque-Assurance), avec posture Tech Lead.

> **Note** : Les volumes de données et la taille des compute sont volontairement réduits (contraintes Free Edition et maîtrise des coûts). Tout le reste (architecture, code, gouvernance, documentation, standards) est orienté Production Ready.

## Definition of Done (DoD)
**Référence officielle du projet** : [`docs/definition-of-done.md`](docs/definition-of-done.md)

Cette Definition of Done (style production) s’applique à l’ensemble du projet Trusted Claims et à toutes ses phases.

## Structure du repository

```
Trusted_Claims/
  databricks.yml              # Asset Bundle racine
  pyproject.toml              # Config centralisée (Black, Ruff, mypy, pytest)
  docs/
    standards.md              # Standard de développement (référence)
    definition-of-done.md
    git-conventions.md
    cost-rules.md
    roadmap-production.md
    adr/                      # Architecture Decision Records
  resources/
    schemas.yml               # Schemas UC (IaC)
    jobs/                     # Définitions des jobs Databricks
  src/
    trusted_claims/
      common/                 # Checks, logging, tags partagés
      claims/                 # Domaine claims (bronze / silver / gold)
      policies/               # Domaine policies
      customers/              # Domaine customers
  notebooks/
    claims/                   # Notebooks pipeline claims
```

## Domaines

| Domaine | Schemas UC | Statut |
|---------|-----------|--------|
| `claims` | `claims_bronze`, `claims_silver`, `claims_gold` | 🚧 En cours |
| `policies` | `policies_bronze`, `policies_silver`, `policies_gold` | ⏳ Planifié |
| `customers` | `customers_bronze`, `customers_silver`, `customers_gold` | ⏳ Planifié |

## Statut des phases
| Phase | Description | Statut |
|-------|-------------|--------|
| 1 | Initialisation – Repo + standards + règles de coût | ✅ Complétée |
| 2 | Medallion – Bronze/Silver/Gold + ADR | 🚧 En cours |
| 3 | Data Quality classique – Expectations PySpark/SQL + quarantaine | ⏳ |
| 4 | Data Quality DLT – Pipeline Triggered + Expectations natives | ⏳ |
| 5 | Comparaison – ADR des deux approches | ⏳ |
| 6 | Data Contract & SLA – Contrat formalisé sur une table Gold | ⏳ |
| 7 | Monitoring & Gouvernance – Lakehouse Monitoring + lineage + tags | ⏳ |
| 8 | Droits UC – 2 personas avec privilèges adaptés | ⏳ |
| 9 | Observabilité & RCA – System tables + simulation d’incident | ⏳ |
| 10 | Alerting | ⏳ |
| 11 | Tests & Documentation – README complet | 

## Règles de coût (résumé)
- Priorité absolue au **Serverless** (SQL Warehouses, Jobs, DLT si disponible)
- Clusters classiques : `autotermination_minutes ≤ 10`
- DLT/Lakeflow : mode **Triggered** + Serverless uniquement
- Volumes de données réduits (quelques milliers de lignes)
- Nombre d’exécutions limité pendant le POC
- Suivi des coûts via system tables (`system.billing.usage`, etc.)
- Objectif : coût total documenté **< 30 €**

Voir `docs/cost-rules.md` pour le détail.

## Prérequis
- Azure Databricks Workspace avec Unity Catalog activé
- Accès à un catalogue (ex. `data_quality`)
- Permissions pour créer schemas, tables, jobs, pipelines et monitorer les system tables

