# Road to Production – Trusted Claims

Ce document décrit les évolutions nécessaires pour passer du POC (Databricks Free Edition) à une plateforme de production.

## 1. Synthèse

| Domaine              | POC (Free Edition)                  | Production                                      |
|----------------------|-------------------------------------|-------------------------------------------------|
| Compute              | Serverless + quotas                 | Serverless + clusters classiques, autoscaling   |
| Volumes              | 1k–5k lignes synthétiques           | Millions / milliards, sources réelles           |
| Pipelines            | Notebooks / 1 pipeline Triggered    | Lakeflow production, Jobs orchestrés, CI/CD     |
| Qualité              | Expectations de démonstration       | Contrats bloquants + SLA                        |
| Observabilité        | Basique                             | Monitoring complet + alerting industriel        |
| Gouvernance          | Minimale                            | SSO, SCIM, Private Link, audit                  |
| Coût                 | 0 €                                 | Budgets, right-sizing, commitments              |

## 2. Changements par domaine

### Compute & Infrastructure
- Ajout de clusters classiques (Jobs, All-purpose) avec autoscaling et Photon
- SQL Warehouses dimensionnés selon la charge
- Possibilité de commitments ou capacity réservée
- Multi-workspace (dev / staging / prod)

### Données & Performance
- Connexion aux sources réelles (fichiers, bases, event hubs, APIs)
- Liquid Clustering ou partitioning adapté aux volumes
- Gestion du schema evolution et des données tardives
- OPTIMIZE / VACUUM industrialisés

### Pipelines & Orchestration
- Pipelines Lakeflow en mode production (Triggered ou Continuous)
- Jobs multi-tâches avec dépendances, retries et notifications
- Asset Bundles avec cibles `dev`, `staging`, `prod`
- Pipeline CI/CD (validation du bundle + déploiement)

### Qualité & Contrats
- Expectations et Data Contracts deviennent bloquants
- Quarantaine opérationnelle avec processus de remédiation
- SLA mesurés et suivis

### Observabilité & Alerting
- Lakehouse Monitoring à l’échelle
- Anomaly detection fine
- Alerting intégré (Slack, Teams, PagerDuty, ServiceNow…)
- Dashboards de qualité, lineage et coûts en continu
- Runbooks de RCA

### Gouvernance & Sécurité
- Unity Catalog d’entreprise (metastore partagé)
- SSO + provisioning SCIM
- Private Link / VNet injection
- Tags, ownership et matrice de droits par persona
- Audit logs et exigences réglementaires (Solvency II, etc.)

### FinOps
- Budgets et alertes de coût
- Tagging pour le chargeback
- Right-sizing continu
- Suivi via system tables + outils FinOps

## 3. Ce qui reste inchangé
- Architecture Medallion
- Principes de qualité by design (Expectations, quarantaine, contrats)
- Observabilité native (lineage, tags, ownership, system tables)
- Infrastructure as Code via Asset Bundles
- Posture Tech Lead (standards, ADR, documentation)

## 4. Prochaines étapes recommandées (post-POC)
1. Définir les environnements cibles (dev/staging/prod)
2. Industrialiser le bundle avec plusieurs targets
3. Connecter une première source réelle
4. Mettre en place le monitoring et l’alerting de base
5. Formaliser les SLA et le processus de RCA

---
*Document de référence pour le passage à l’échelle du projet Trusted Claims.*