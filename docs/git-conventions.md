# Conventions Git – Trusted Claims

Ce document définit les règles de commits pour garder un historique propre, lisible et professionnel.

## 1. Conventional Commits

Nous suivons la spécification [Conventional Commits](https://www.conventionalcommits.org/).

### Format

- **type** : nature du changement (obligatoire)
- **scope** : zone impactée (optionnel mais recommandé)
- **description** : courte, à l’impératif, sans point final

### Types autorisés

| Type       | Description                                      | Exemple                                      |
|------------|--------------------------------------------------|----------------------------------------------|
| `feat`     | Nouvelle fonctionnalité                          | `feat(bronze): add synthetic claims generator` |
| `fix`      | Correction de bug                                | `fix(silver): correct null handling on amount` |
| `docs`     | Documentation uniquement                         | `docs: update README with business context`  |
| `style`    | Changements de formatage (pas de logique)        | `style: format SQL notebooks`                |
| `refactor` | Refactoring sans ajout de feature ni fix         | `refactor(expectations): extract common checks` |
| `perf`     | Amélioration de performance                      | `perf(gold): optimize claims aggregation`    |
| `test`     | Ajout ou modification de tests                   | `test: add data quality expectations tests`  |
| `chore`    | Tâches techniques (build, dépendances, config)   | `chore: update databricks bundle variables`  |
| `ci`       | Changements liés à la CI/CD                      | `ci: add bundle validation workflow`         |

### Scopes recommandés pour ce projet
- `bronze`, `silver`, `gold`
- `claims`
- `expectations`
- `dlt`
- `monitoring`
- `uc` (Unity Catalog)
- `bundle`
- `docs`
- `adr`

### Exemples complets
```bash
feat(bronze): generate synthetic claims dataset with quality issues

docs: add Trusted Claims business context to README

feat(silver): implement expectations and quarantine table

docs(adr): document medallion architecture decision

chore: adapt cost rules for Databricks Free Edition