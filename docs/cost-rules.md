# Règles d’optimisation des coûts – Trusted Claims

**Objectif** : Maintenir le coût total **< 30 €** tout en démontrant les capacités production-ready.

## Environnement : Databricks Free Edition
- Compute : Serverless uniquement
- Coût cible : **0 €** (respect des quotas journaliers)
- SQL Warehouse : 1 × 2X-Small
- Jobs : ≤ 5 tâches concurrentes
- Pipelines Lakeflow : 1 actif par type
- Volumes de données : très réduits (1k–5k lignes max)

## 1. Priorité Serverless
- **SQL Warehouses** : Serverless uniquement (pas de Classic).
- **Jobs** : Compute Serverless (Jobs Serverless) en priorité.
- **Delta Live Tables / Lakeflow** : mode **Triggered** + Serverless (si disponible dans la région).
- Éviter les clusters interactifs longs.

## 2. Clusters classiques (si absolument nécessaires)
- `autotermination_minutes` **≤ 10**
- Taille minimale (ex. `i3.xlarge` ou équivalent le plus petit adapté)
- Pas de pools persistants
- Single-node lorsque possible pour les tests

## 3. Volumes de données
- Jeux de données synthétiques ou très réduits :
  - Bronze : 1 000 – 5 000 lignes
  - Silver / Gold : proportionnellement plus petits
- Pas de fichiers volumineux ni de full loads répétés.

## 4. Fréquence d’exécution
- Jobs et pipelines : déclenchements manuels ou planifiés très espacés pendant le développement.
- Pas de schedules fréquents (pas de cron */5, etc.).
- Désactiver les schedules une fois la démonstration faite.

## 5. Monitoring des coûts
- Utiliser les **system tables** :
  - `system.billing.usage`
  - `system.compute.clusters` / `system.compute.warehouses`
  - `system.lakeflow.pipelines` (si applicable)
- Documenter :
  - Coût estimé / réel par composant
  - Recommandations pour passage en production

## 6. Bonnes pratiques complémentaires
- Liquid Clustering ou Z-ORDER uniquement si le volume le justifie .
- OPTIMIZE et VACUUM contrôlés (VACUUM avec retention raisonnable).
- Pas de Photon si le gain n’est pas démontré sur de petits volumes (Serverless l’active souvent automatiquement).
- Préférer SQL Warehouses Serverless pour les requêtes ad-hoc et le monitoring.

## 7. Estimation cible
| Composant | Estimation max |
|-----------|----------------|
| Warehouse Serverless | 10 € |
| Jobs Serverless | 8 € |
| DLT Triggered Serverless | 7 € |
| Autres (monitoring, storage) | 5 € |
| **Total** | **< 30 €** |

Toute déviation significative doit être documentée et justifiée.

---
*Ces règles s’appliquent à toutes les phases du projet Trusted Claims.*