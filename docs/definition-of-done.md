# Definition of Done – Trusted Claims

Ce document définit les critères qui doivent être remplis pour qu’un livrable (table, pipeline, notebook, contrat, etc.) soit considéré comme **Done**.

Il s’applique à toutes les phases du projet et sert de référence commune (style squad data en production).

## 1. Critères généraux (applicables à tout livrable)

- [ ] Le code ou l’artefact est versionné dans le repository
- [ ] Il respecte les standards du projet (`docs/standards.md`)
- [ ] La documentation associée est à jour
- [ ] Aucun secret ou credential n’est présent en clair
- [ ] Le coût a été pris en compte (Serverless prioritaire, volumes maîtrisés)

## 2. Critères spécifiques Data / Lakehouse

### Tables & Pipelines
- [ ] Architecture Medallion respectée (Bronze / Silver / Gold)
- [ ] Nommage conforme aux conventions
- [ ] Expectations ou règles de qualité implémentées
- [ ] Table de quarantaine présente si des rejets sont possibles
- [ ] Tags Unity Catalog posés (`owner`, `domain`, `layer`, `sensitivity`)
- [ ] Ownership défini
- [ ] Description de la table renseignée dans Unity Catalog

### Qualité & Contrats
- [ ] Data Contract formalisé pour les tables Gold critiques
- [ ] SLA défini (fraîcheur, complétude, etc.)
- [ ] Comparaison ou justification classique vs DLT documentée si les deux approches sont utilisées

### Observabilité & Gouvernance
- [ ] Lineage visible
- [ ] Lakehouse Monitoring configuré sur les tables critiques (ou justification)
- [ ] Alerting défini pour les échecs de qualité ou de pipeline
- [ ] Possibilité de réaliser un RCA via system tables et lineage

### Sécurité & Droits
- [ ] Privilèges Unity Catalog appliqués selon le principe du moindre privilège
- [ ] Personas documentés (au moins 2)

### Tests & Validation
- [ ] Tests unitaires automatisés présents et verts pour la logique pure dans `src/`
- [ ] Tests d’intégration / transformation présents pour **toutes les couches** (Bronze, Silver, Gold)
- [ ] Couverture des règles de qualité, quarantaine et agrégats métier
- [ ] Les tests passent en local (`pytest`) avant le commit
- [ ] Le livrable a été exécuté avec succès sur l’environnement cible
- [ ] Validation métier ou technique obtenue

## 3. Critères de fin de phase / release

Une phase est Done seulement si :
- [ ] Tous les livrables de la phase respectent le DoD ci-dessus
- [ ] L’ADR correspondant est rédigé et accepté (si décision structurante)
- [ ] Le README et la documentation sont à jour
- [ ] Le coût réel ou estimé est documenté
- [ ] La checklist de la phase est cochée

## 4. Definition of Done du projet complet

Le projet Trusted Claims est considéré terminé seulement si l’ensemble des éléments suivants sont livrés et conformes au DoD :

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
- Coût optimisé et documenté

---
*Ce DoD est la référence pour toutes les phases. Il peut être ajusté en rétrospective si le projet évolue.*
