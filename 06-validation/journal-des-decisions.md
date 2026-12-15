# Journal des décisions — Smart Fridge

> Proposition à ajouter à `06-validation/journal-des-decisions.md`. Les décisions spécifiques aux risques R01–R18 restent à prendre après les preuves indiquées dans `../02-plan-de-management/registre-des-risques.md`.

## D-2026-12-15-01 — Gantt V2.12 comme base des tickets Linear

**État :** instruction de travail de l’utilisateur appliquée aux tickets; vérification des pointeurs Git distants en direct encore requise.

- **Date :** 15/12/2026
- **Décideur :** Jean-Philippe Perrin
- **Décision :** retenir le Gantt V2.12 daté du 15/12/2026 comme référence de travail pour l’alignement documentaire et les tickets WBS de Linear, conformément à l’instruction de travail reçue. Les échéances Linear reprennent la date de fin de chaque tâche et les dépendances reprennent les prédécesseurs du classeur. La charge et les affectations ne sont pas un engagement d’équipe tant que capacité et responsables nominatifs ne sont pas confirmés.
- **Motif :** garder les tickets traçables sans présenter les estimations de travail comme des engagements fermes.
- **Références :** JEA-6 à JEA-42 et JEA-55 à JEA-71 pour les 54 tâches WBS; JEA-14 mise à jour Gantt; R15 dans `../02-plan-de-management/registre-des-risques.md`.
- **Révision :** à toute modification approuvée du Gantt ou de la capacité; les échéances Linear de cette mise à jour sont alignées sur le classeur V2.12 fourni.

## D-2026-12-15-02 — Tolérance aux risques

**État :** objectif « risque zéro » reformulé comme zéro risque critique non traité ou accepté par défaut; les traitements individuels restent à décider après preuve.

- **Date :** 15/12/2026
- **Décideur :** Jean-Philippe Perrin
- **Décision :** viser zéro risque critique non traité ou accepté par défaut à chaque jalon; aucun risque résiduel n’est accepté implicitement. Le risque zéro absolu ne peut pas être démontré.
- **Motif :** rendre l’exigence « risque zéro » vérifiable par des preuves, des responsables et des gates de décision.
- **Références :** JEA-18; R01–R18 dans `../02-plan-de-management/registre-des-risques.md`.
- **État :** 18 risques ouverts, aucun contrôle vérifié, aucun risque clos. R15 bloque D4 jusqu’à vérification de la capacité, rebaseline et accord humain. Le jalon D4 reste planifié le 18/12/2026, sans valeur d’approbation automatique.

## Registre des décisions spécifiques par risque

| Risque | Décision prise à ce jour | Suite / emplacement de la décision |
|---|---|---|
| R01–R18 | Aucune décision spécifique de traitement ou d’acceptation n’est prise par le présent document. Les actions du registre sont des propositions. | Consigner chaque choix après revue des preuves ici, avec ID `D-AAAA-MM-JJ-NN`; mettre le même ID et le statut à jour dans `../02-plan-de-management/registre-des-risques.md` et lier le ticket Linear concerné. |

## Modèle de décision à ajouter pour chaque arbitrage futur

- **ID :** D-AAAA-MM-JJ-NN
- **Date / décideur :**
- **Risque(s) Rxx :**
- **Options examinées et preuves :**
- **Choix :** éviter / réduire / transférer / accepter avec justification / arrêter
- **Motif et conséquences :**
- **Contrôle, responsable et date de revue :**
- **Risque résiduel (P/I) et approbateur :**
- **Tickets Linear / livrables liés :**

## État Git observé au 15/12/2026

- Dépôt local : branche `main`, commit `a0fd032` (`docs: add Smart Fridge reference brochures`). Les pointeurs locaux `origin/main`, `school/main` et `origin/HEAD` sont sur ce commit. Le statut indique un ZIP d’intégration non suivi; il est conservé sans modification.
- Le clone local indique donc un alignement des références distantes mises en cache, mais aucun fetch réseau frais n’a été effectué dans cette revue. Un accès GitHub via MCP au dépôt école a retourné 404 et la résolution DNS GitHub est indisponible sur l’hôte; la tête réelle des serveurs n’a pas pu être vérifiée.
- Aucun fichier n’a été modifié dans le clone réel, aucun commit ni push n’a été fait. Les contenus de cette livraison sont préparés dans une copie de travail distincte pour revue et application manuelle par Jean-Philippe.


### Point de séquencement D4 à confirmer

Le Gantt V2.12 place les livrables 5.8, 5.9 et le jalon 5.11 au 18/12/2026. La dépendance est explicite, mais l’ordre à l’intérieur de la journée n’est pas détaillé. Le sponsor/Conseil doit confirmer que les communications et la revue qualité sont disponibles avant la séance de décision; HP-14 fixe D4 au 18/12/2026. Si les prérequis manquent, le Conseil statue sur un No-Go/compléments ou autorise formellement une modification du Gantt avant toute poursuite. Aucun Go n’est implicite.
