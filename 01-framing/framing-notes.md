# Framing — Notes de travail

> Mémoire évolutive du pôle Framing. Les faits, hypothèses et décisions doivent être distingués.

## État actuel
- Statut : cadrage des automatisations du projet en cours.
- Dernière mise à jour : 2026-11-09.

## Règles retenues dans le flux, à confirmer par les deux collaborateurs
- Linear est demandé comme source de vérité des tâches ; le Gantt reste la vue de planification ; Notion porte les spécifications et décisions.

## Hypothèses et points à vérifier
- Le Gantt adapté couvre le 26/10/2026–20/12/2026 et comprime un modèle de 28 semaines en 8 semaines ; les durées et le périmètre restent à valider.
- Le projet étudie la faisabilité et la viabilité avant une décision Go/No-Go ; il ne construit pas le produit.
- Les tâches postérieures aux jalons Go/No-Go restent conditionnelles à une approbation humaine.
- L’architecture Notion retrouvée est marquée non vérifiée et mentionne une validation par les deux collaborateurs.

## Questions ouvertes
- Quels critères et preuves doivent permettre de passer chaque tâche Linear à `Done` ?
- Quelles tâches du Gantt sont dans le périmètre de l’étude actuelle, notamment les tâches postérieures à Go/No-Go ?

## Historique des travaux

### 2026-11-09 — Routage des notes et suivi Linear
- Travail réalisé : création du projet Linear `Smart Fridge` (P-JEA-1) et de la tâche de configuration JEA-5 ; création du Gantt adapté sur 8 semaines.
- Résultat : le pôle conserve cette mémoire dans `framing-notes.md` ; les statuts devront suivre le travail réel et les preuves.
- Livrables concernés : `project-framing.md`, `research-plan.md`, `roadmap.md`.
- Références : [Projet Linear](https://linear.app/jeanperrin25/project/smart-fridge-d4abf4d269f8), [JEA-5](https://linear.app/jeanperrin25/issue/JEA-5/configurer-le-flux-de-travail-smart-fridge-entre-linear-notion-et-git).

## Actions et tâches Linear
- [ ] Valider le périmètre et les critères d’acceptation avant l’import des tâches du Gantt.
  - Critères d’acceptation : chaque tâche a un résultat attendu vérifiable, une dépendance explicite si applicable et une preuve de fin.
  - Référence Linear : JEA-5.

## Prochaine étape
Confirmer le périmètre de l’étude et les critères de fin avant tout import en masse.

## 2026-11-09 — Consolidation du périmètre prototype
- Décision validée : le prototype est un banc d'essai technique indépendant,
  sans réfrigérateur réel.
- Objectif : démontrer mesure réelle, transmission, visualisation et alerte.
- Le prototype ne remplace pas l'étude globale de faisabilité et ne vaut pas
  décision Go pour construire le produit.
- Le dossier de cadrage complet V1 (35 pages, daté du 26/10/2026) est une
  référence à intégrer dans `04-reference/`.
- Point de cohérence : conserver la distinction entre cadrage du produit
  et expérimentation technique limitée.
