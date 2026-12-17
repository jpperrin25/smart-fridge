# Registre des risques - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 15-12-2026 | Version initiale : 18 risques |
| 1.1     | 15-12-2026 | Plan de traitement et références réglementaires |
| 2.0     | 16-12-2026 | Registre resserré sur les 7 risques majeurs, dont 2 risques marché ; échelles justifiées ; impact sur le planning, le budget, les ressources et les compétences ; documents à mettre à jour. R4 aligné sur le Gantt 2.19 |
| 2.1     | 17-12-2026 | Pilote des risques R3 et R4 renommé : acheteur supply chain |

Ce document identifie les risques majeurs du projet, leur probabilité, leur impact et leur traitement. Il est tenu à jour par le chef de projet dans le cadre de la tâche 10.1 du [Gantt](gantt.xlsx) et revu à chaque point de décision (D1 à D4).

---

## 1. Méthode

| Note | Probabilité (P) | Impact (I) |
|---|---|---|
| 1 | Très peu probable | Négligeable : absorbé sans changement de planning ni de budget |
| 2 | Peu probable | Faible : quelques jours de retard ou un surcoût absorbé par la réserve |
| 3 | Possible : indices partiels dans les sources | Moyen : une tâche ou un livrable à reprendre |
| 4 | Probable : indices concordants dans les sources | Fort : jalon décalé, marge ou budget revu |
| 5 | Quasi certain | Critique : décision go / no-go remise en cause ou arrêt du projet |

Le score est le produit P × I. Un risque est **critique** à partir de 15 et **majeur** de 10 à 14. Les échelles et les seuils sont une proposition de l'équipe ; chaque note de probabilité est justifiée par une source ou une hypothèse dans la section 3.

---

## 2. Registre

| ID | Risque | Catégorie | P | I | Score | Pilote | Tâches du Gantt |
|---|---|---|---:|---:|---:|---|---|
| R1 | La recherche primaire ne confirme pas le besoin sur un segment suffisant | Marché : adoption | 3 | 5 | 15 | UX researcher | 2.3, D1, 6.9 |
| R2 | Le prix et la différenciation ne suffisent pas face aux modèles à caméra et aux applications gratuites | Marché : prix et concurrence | 4 | 4 | 16 | Product manager | 2.2, 3.2, D2, 9.1 |
| R3 | Le coût unitaire des modules connectés dépasse les hypothèses et réduit la marge | Financier | 3 | 4 | 12 | Acheteur supply chain | 4.2, 6.4, 8.3 |
| R4 | Les délais de livraison des composants retardent les prototypes ou la présérie | Approvisionnement | 4 | 4 | 16 | Acheteur supply chain | 6.7, 8.3, 8.4 |
| R5 | L'inventaire automatique reste en dessous du seuil de fiabilité | Technique | 3 | 4 | 12 | Architecte IoT | 4.1, D3, 7.5 |
| R6 | La certification est retardée ou échoue, notamment sur la cybersécurité et les données | Réglementaire | 3 | 5 | 15 | Ingénieur conformité | 4.4, 7.7, 8.1 |
| R7 | Le recrutement de l'équipe de développement prend plus de 8 semaines | Ressources | 3 | 4 | 12 | Chef de projet | 6.1, 7.1 à 7.3 |

---

## 3. Analyse et traitement

### R1 - Désirabilité non confirmée (score 15, critique)

- **Justification de P = 3** : le gaspillage à domicile est documenté (ADEME), mais l'intérêt pour un réfrigérateur connecté ne concerne qu'environ une personne sur dix (baromètre Qualitel-Ipsos). La décision D1 a été prise sous condition, sur la seule recherche documentaire (voir la [synthèse de recherche](../01-cadrage/synthese-recherche/synthese-de-recherche.md)).
- **Impact** : planning (retour à l'étude de marché ou arrêt), budget (études à refaire).
- **Prévention** : mener la recherche primaire (entretiens et questionnaire) avant l'engagement de la commande de série (tâche 6.9 du Gantt, du 18/01 au 05/02/2027) ; cibler un segment précis plutôt que le grand public.
- **Réponse** : si les seuils de D1 ne sont pas atteints, retour à l'étape 2 avec d'autres segments, ou arrêt présenté au sponsor.
- **Documents à mettre à jour** : synthèse de recherche, Gantt (tâche 6.9), budget.

### R2 - Prix et différenciation insuffisants (score 16, critique)

- **Justification de P = 4** : des réfrigérateurs à caméra sont vendus entre 750 € et 1 000 € depuis 2017, et les applications anti-gaspillage sont gratuites (synthèse de recherche, section 2).
- **Impact** : budget (prix et marge revus), planning (retour à l'idéation si D2 n'est pas atteint).
- **Prévention** :
  - adoption : bêta auprès de 10 foyers (7.6) avant la stratégie de lancement ;
  - prix : mesurer le prix acceptable dans le questionnaire (2.3), calculer la marge en trois scénarios avant D2 ;
  - concurrence : différencier par la fiabilité de l'inventaire (quantités partielles, lots, distinction DLC / DDM), pas par la seule caméra ; modèle de référence sans abonnement.
- **Réponse** : revoir le concept ou le prix en revenant à l'idéation (étape 5) ; arrêt si aucun levier n'est identifié.
- **Documents à mettre à jour** : feuille de route (D2), budget.

### R3 - Coût unitaire supérieur aux hypothèses (score 12, majeur)

- **Justification de P = 3** : les prix des composants électroniques sont orientés à la hausse en 2026, sous l'effet de la demande liée à l'intelligence artificielle ([Sourceability, 3e trimestre 2026](https://sourceability.com/post/q3-2026-lead-time-report-highlights)).
- **Impact** : budget (marge unitaire et point mort), ressources (nomenclature à revoir).
- **Prévention** : chiffrer le coût unitaire sur offres fournisseurs (4.2) et non sur prix catalogue ; vérifier à D3 que la marge de D2 tient avec les coûts confirmés.
- **Réponse** : simplifier la nomenclature (concept sans écran) ou relever le prix dans la fourchette intermédiaire.
- **Documents à mettre à jour** : budget, liste des ressources.

### R4 - Délais de livraison des composants (score 16, critique)

- **Justification de P = 4** : le marché affiche des délais de 26 semaines ou plus pour les microcontrôleurs et les capteurs ([Avnet Silica, 3e trimestre 2026](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes)).
- **Impact** : planning (prototypes, présérie et jalon « Prêt à commercialiser » décalés ; la réserve de 10 jours de la tâche 9.4 ne couvre pas un retard de plusieurs semaines), budget (stock de sécurité).
- **Prévention intégrée au Gantt** (version 2.19, hypothèse HP-20) : les composants de présérie et de série initiale (8.3) sont commandés dès la validation de la nomenclature (6.4), avec un délai de 26 semaines ; ils sont livrés le 10/09/2027, avant le début de la présérie (27/09/2027).
- **Points restant ouverts** : les composants des prototypes (6.7) gardent un délai de 4 semaines, en supposant un achat en petites quantités sur le stock des distributeurs ; la commande de série est passée avant la validation des prototypes (7.4), ce qui expose à une modification de nomenclature.
- **Prévention complémentaire** : qualifier au moins deux fournisseurs par composant critique (seuil de D3) ; choisir des composants disponibles chez plusieurs distributeurs ; réserver le stock des composants des prototypes dès la fin de 6.4.
- **Réponse** : substituer un composant équivalent déjà qualifié ; décaler le jalon de commercialisation après accord du sponsor.
- **Documents à mettre à jour** : liste des ressources (délai de 8.3, période de l'acheteur), budget (engagement de la commande dès mars 2027).

### R5 - Fiabilité de l'inventaire insuffisante (score 12, majeur)

- **Justification de P = 3** : l'inventaire par caméra des modèles concurrents reste partiel selon Test-Achats (synthèse de recherche, section 2) ; l'identification par code-barres dépend de la couverture du catalogue Open Food Facts.
- **Impact** : planning (preuve de concept et développement à reprendre), compétences (traitement d'image ou données produit).
- **Prévention** : mesurer le taux d'identification sur le banc d'essai avec 50 produits (seuil de 90 % fixé pour D3) ; prévoir une correction manuelle dans l'application.
- **Réponse** : limiter la première version au scan du code-barres avec confirmation de l'utilisateur ; reporter la lecture des dates.
- **Documents à mettre à jour** : feuille de route (D3), Gantt (4.1, 7.1).

### R6 - Certification retardée ou refusée (score 15, critique)

- **Justification de P = 3** : le laboratoire externe est retenu sous réserve de disponibilité (hypothèse HP-11) ; le [Cyber Resilience Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R2847) s'applique à partir du 11/12/2027, une semaine avant le jalon « Prêt à commercialiser » (17/12/2027) ; le produit traite des données personnelles soumises au RGPD.
- **Impact** : planning (commercialisation impossible sans conformité), budget (nouvelle campagne d'essais), compétences (cybersécurité).
- **Prévention** : réserver le laboratoire dès la décision go / no-go ; intégrer les exigences de sécurité dès l'architecture (6.2) ; audit de sécurité avant certification (7.7) ; minimisation des données collectées.
- **Réponse** : corriger les écarts et repasser les essais concernés ; décaler le jalon après accord du sponsor.
- **Documents à mettre à jour** : Gantt (8.1), budget, profils et compétences.

### R7 - Recrutement plus long que prévu (score 12, majeur)

- **Justification de P = 3** : le Gantt prévoit 8 semaines pour recruter 9 personnes (hypothèse HP-10), sur des profils de développement embarqué, backend, mobile et QA.
- **Impact** : planning (développement 7.1 à 7.3 décalé, chemin critique), ressources, budget (prestataires plus coûteux).
- **Prévention** : lancer les recrutements dès la décision go / no-go ; prévoir la contractualisation de prestataires en solution de repli.
- **Réponse** : démarrer le développement avec des prestataires ; prioriser le backend et l'application, qui n'attendent pas les prototypes.
- **Documents à mettre à jour** : Gantt (6.1), liste des ressources, budget.

---

## 4. Suivi

Le registre est revu à chaque point de décision et lors des comités de pilotage (10.1). Lorsqu'un risque survient ou que sa note change, le chef de projet met à jour les documents indiqués et décrit le changement dans leur tableau des versions.