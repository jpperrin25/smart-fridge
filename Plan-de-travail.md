# Smart Fridge — plan de travail et architecture documentaire

## Présentation

Le projet évalue l’opportunité, la faisabilité et la viabilité d’un réfrigérateur connecté afin de préparer une décision Go/No-Go. Le produit physique et son industrialisation ne sont pas engagés par cette étude. Le seul périmètre technique immédiat est une preuve de concept restreinte sur banc indépendant, selon `05-prototype/`.

## Organisation actuelle du dépôt

```text
01-cadrage/
  document-de-cadrage.md
  plan-de-recherche.md
  feuille-de-route.md
02-plan-de-management/
  pmp-maitre.md
  gantt.xlsx
  profils-et-competences.md
  liste-des-ressources.md
  budget.md
  registre-des-risques.md
03-communication/
  communication-interne.md
  communication-executive.md
04-references/
  sources.md
  Plaquettes_fictives/
05-prototype/
  perimetre-prototype.md
  architecture.md
  materiel.md
  plan-de-test.md
06-validation/
  criteres-acceptation.md
  journal-des-decisions.md
  revue-finale.md
```

## Méthode de pilotage

Le Gantt `02-plan-de-management/gantt.xlsx` version 2.12 décrit les 54 tâches WBS, leurs dates, dépendances, charges et profils fonctionnels. Linear assure le suivi des tâches et preuves. Les dates sont une baseline planifiée, pas une preuve d’exécution. Les phases 6–9 restent soumises à un Go explicite au jalon 5.11.

Le document maître PMP donne le cadre; budget, risques, ressources, communication, prototype et validation restent dans leurs documents spécialisés. Toute évolution de portée, calendrier, coût, capacité ou critère est évaluée et consignée avant réconciliation du Gantt/Linear.

## Ordre de travail lié au Gantt

1. Cadrage et hypothèses (phase 1).
2. Recherche marché, concurrence et utilisateurs; synthèse puis D1 (phase 2).
3. Idéation, proposition de valeur et viabilité puis D2 (phase 3).
4. Faisabilité technique, fournisseurs, capacité industrielle, cybersécurité/RGPD, synthèse puis D3 (phase 4).
5. Périmètre MVP et livrables PMP; budget, risques, communication, revue qualité et D4 (phase 5).
6. Conception détaillée, développement, essais, certification, industrialisation et préparation du lancement (phases 6–9) seulement après Go.
7. Pilotage transversal (phase 10).

## Contrôles de rendu

- Vérifier les liens internes et les références aux noms français de fichiers.
- Distinguer travaux effectués, proposés, planifiés et conditionnels.
- Recalculer budget et charge à partir du Gantt et de taux/sources validés.
- Ne pas déclarer tests, décisions, commandes ou conformité sans preuve.
- Préparer une revue finale avec écarts et décisions requises.
- Les plaquettes fournisseurs/personas/prix sont fictives et servent uniquement de supports pédagogiques.
