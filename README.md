# SMART FRIDGE
## Étude de cadrage, faisabilité et viabilité — Epitech

**Projet pédagogique : FroidNova Électroménager**

Smart Fridge vise à étudier l'opportunité de lancer un réfrigérateur connecté.
L'objectif est de préparer une décision Go/No-Go à partir d'une analyse du
besoin utilisateur, de la faisabilité technique et opérationnelle, des
ressources, des coûts et des risques.

> Le projet ne vise pas la fabrication d'un réfrigérateur réel.
> Un banc d'essai technique indépendant est prévu pour vérifier une chaîne
> limitée de mesure, transmission, visualisation et alerte de température.

## Objectifs du projet

- Définir le problème, les hypothèses et le périmètre.
- Préparer les recherches marché, utilisateurs et concurrence.
- Étudier les options techniques et opérationnelles.
- Structurer le PMP, le Gantt, les ressources, le budget et les risques.
- Préparer les communications et la revue Go/No-Go.
- Documenter une expérimentation technique indépendante et limitée.

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `01-framing/` | Cadrage, plan de recherche, roadmap et notes |
| `02-pmp/` | PMP, Gantt, profils, ressources, budget, risques |
| `03-communication/` | Communications interne et exécutive |
| `04-reference/` | Documents sources et références pédagogiques |
| `05-prototype/` | Périmètre, matériel, architecture et tests du banc d'essai |
| `06-validation/` | Critères d'acceptation, revue finale et décisions |

Les fichiers racine `Plan-de-travail.md` et `Suivi-des-livrables.md`
restent les documents transverses de référence.

## Documents de référence

- `04-reference/Smart_Fridge_Epitech_Cadrage_Complet_V1.pdf`
  — dossier de cadrage complet, V1 du 26 octobre 2026.
- `Smart_Fridge_Document_de_cadrage.pdf`
  — synthèse de cadrage initiale.
- `02-pmp/gantt.xlsx`
  — planning de travail évolutif.

Le PDF de 35 pages doit être ajouté manuellement dans `04-reference/`.
Ne pas remplacer le document d'une page existant.

## Organisation du travail

| Outil | Responsabilité |
|---|---|
| Notion | Spécifications et décisions durables |
| Linear | Tâches, responsables, statuts et échéances |
| Gantt Excel | Vue de planification et dépendances |
| GitHub | Fichiers, versions et historique |

Les deux dépôts distants configurés sont :
- Dépôt personnel : `jpperrin25/smart-fridge`
- Dépôt Epitech : `EpitechMscProPromo2029/T-CEN-500-REN-5-1-smartFridgef-2`

Le hook `.githooks/post-commit` pousse la branche courante vers les deux
remotes autorisés après un commit. Il vérifie leurs URL et n'utilise jamais
de force push.

## Prototype technique indépendant

Le banc d'essai utilise comme référence :
- ESP32 DevKit
- Sonde DS18B20
- Résistance 4,7 kΩ
- Breadboard et câbles
- Alimentation USB basse tension
- LED ou buzzer recommandé

Chaîne visée : sonde → ESP32 → Wi-Fi → application → visualisation et alerte.

Le protocole HTTP ou MQTT reste à décider. Aucun raccordement au circuit
frigorifique ou au secteur 230 V n'est prévu.

## Planning et gouvernance

- Fenêtre projet : 26/10/2026 au 20/12/2026.
- Capacité habituelle déclarée : 4 h par personne et par semaine.
- Plafond exceptionnel : 10 h par personne et par semaine, non constitutif
  d'une charge normale.
- Les estimations de charge restent à auditer et à confirmer.
- Les décisions Go/No-Go et les phases conditionnelles exigent une
  validation humaine.

## Statut documentaire

Ce dépôt contient des documents de travail évolutifs. Une hypothèse,
une estimation ou une proposition ne constitue pas une validation.
Les recherches prévues ne doivent pas être présentées comme des résultats
déjà obtenus.

Dernière consolidation documentaire : 09/11/2026.
