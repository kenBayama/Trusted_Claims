# Trusted Claims – Observabilité des Sinistres (Banque-Assurance)

**Cas d’usage métier** : Fiabilité des données de sinistres et de provisionnement.

Les équipes Finance, Risque et Conformité ont besoin de chiffres de sinistres fiables, traçables et à jour pour :
- Le provisionnement technique
- Le reporting réglementaire
- La détection d’anomalies et la maîtrise du risque

Aujourd’hui, les problèmes de qualité (doublons, données incomplètes, retards) sont découverts trop tard, ce qui génère du stress en audit, des provisions incorrectes et des décisions tardives.

**Objectif du projet** : Démontrer une plateforme Databricks production-ready qui garantit la qualité, l’observabilité et la traçabilité des données de sinistres, avec posture Tech Lead.

## Definition of Done (DoD) 
La Definition of Done détaillée est disponible dans [`docs/definition-of-done.md`](docs/definition-of-done.md).

Version résumée :
- Medallion + standards documentés
- Expectations classiques **et** DLT/Lakeflow + comparaison (ADR)
- Lakehouse Monitoring + anomaly detection
- Lineage + tags/ownership
- Data Contract/SLA formalisé sur une table Gold
- Simulation d’incident RCA documentée
- Gestion des droits UC (2 personas)
- Alerting
- Observabilité system tables (jobs, qualité, coûts)
- Tests
- Repo propre
- Coût optimisé et documenté (< 30 €)

## Structure du repository

## Statut des phases
| Phase | Description | Statut |
|-------|-------------|--------|
| 1 | Initialisation – Repo + standards + règles de coût | ✅ Complétée |
| 2 | Medallion – Bronze/Silver/Gold + ADR | ⏳ En attente |
| 3 | Data Quality classique – Expectations PySpark/SQL + quarantaine | ⏳ |
| 4 | Data Quality DLT – Pipeline Triggered + Expectations natives | ⏳ |
| 5 | Comparaison – ADR des deux approches | ⏳ |
| 6 | Data Contract & SLA – Contrat formalisé sur une table Gold | ⏳ |
| 7 | Monitoring & Gouvernance – Lakehouse Monitoring + lineage + tags | ⏳ |
| 8 | Droits UC – 2 personas avec privilèges adaptés | ⏳ |
| 9 | Observabilité & RCA – System tables + simulation d’incident | ⏳ |
| 10 | Alerting | ⏳ |
| 11 | Tests & Documentation – README complet | ⏳ |
| 12 | Positionnement – Bullets CV/LinkedIn Tech Lead | ⏳ |

## Règles de coût (résumé)
- Priorité absolue au **Serverless** (SQL Warehouses, Jobs, DLT si disponible)
- Clusters classiques : `autotermination_minutes ≤ 10`
- DLT/Lakeflow : mode **Triggered** + Serverless uniquement
- Volumes de données réduits (quelques milliers de lignes)
- Nombre d’exécutions limité pendant le POC
- Suivi des coûts via system tables (`system.billing.usage`, etc.)
- Objectif : coût total documenté **< 30 €** (0 € sur Free Edition dans les quotas)

Voir `docs/cost-rules.md` pour le détail.

## Prérequis
- Databricks Free Edition (ou Azure Databricks) avec Unity Catalog
- Catalogue `data_quality` créé
- Permissions pour créer schemas, tables, jobs, pipelines et monitorer les system tables

## Prochaines étapes
Valider cette Phase 1, puis lancer la **Phase 2 – Medallion Architecture**.

---
*Projet Tech Lead – Trusted Claims : Data Quality & Observabilité des données de sinistres (Banque-Assurance).*