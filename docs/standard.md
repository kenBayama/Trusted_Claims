# Standards de développement & architecture – Trusted Claims

## 1. Principes généraux
- **Production-ready mindset** : le code et les artefacts doivent être maintenables, documentés et reproductibles.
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
- PySpark / Spark SQL privilégié.
- Notebooks : un objectif par notebook, paramètres en widgets, logging clair.
- Code réutilisable dans `src/` lorsque pertinent (fonctions de validation, helpers).
- Commentaires en français ou anglais technique, concis.

## 6. Gouvernance Unity Catalog
- Tags obligatoires : `owner`, `domain`, `layer`, `sensitivity`, `sla`.
- Ownership explicite sur les tables Gold.
- Privilèges least-privilege.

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