# Communication interne — Smart Fridge

**Destinataires :** équipe projet et contributeurs fonctionnels\
**Objet :** organisation du travail, baseline de planning et préparation de D4\
**Statut :** support de communication; non envoyé.

## Contexte

Le projet évalue le besoin, la viabilité et la faisabilité d’un réfrigérateur connecté pour FroidNova Électroménager. Le livrable actuel prépare une décision Go/No-Go; il ne lance pas la fabrication du produit. Le banc ESP32/DS18B20 reste une preuve de concept indépendante et basse tension.

## Référence de travail

Le Gantt V2.12 daté du 15/12/2026 comprend 54 tâches WBS et couvre le 26/10/2026 au 17/12/2027. D4 (5.11) est planifié le 18/12/2026. Linear a été mis à jour sur les 54 tâches Gantt (dates de fin, titres, descriptions et dépendances); les 11 fiches de parties prenantes (PA-01 à PA-11) et le ticket distinct PA-00 restent séparés. Les échéances sont des dates planifiées, pas des preuves d’exécution ni des engagements de capacité.

Les activités des phases 6 à 9 ne commencent qu’après une décision Go explicite. Les tâches 5.8, 5.9 et D4 apparaissent au même jour; leur ordre de séance doit être confirmé.

## Organisation et responsabilités

Les documents profils/ressources présentent des rôles et effectifs prévus. Chaque responsable nominatif, disponibilité, capacité, matériel supposé en stock et licence doit être confirmé par l’équipe. Le chef de projet maintient la cohérence du planning, du registre, du budget et des décisions; les experts valident les sujets relevant de leurs compétences.

## Modalités de suivi

- Linear : statut, échéance, dépendances et lien vers preuve.
- Gantt : référence de planning et de charges.
- Dépôt Git : documents versionnés et historique.
- Notes des pôles : hypothèses, points ouverts, historique et prochaine action.
- Journal des décisions : arbitrages et approbations humaines.

Une tâche n’est marquée Done qu’après vérification de ses critères et ajout d’une preuve. Une date échue ne suffit pas.

## Risques à suivre en priorité

- **R15 — planning/capacité :** valider capacité disponible, responsabilités, charges et chemin critique; ne pas déduire un Go de la seule date D4.
- **R07/R09/R13 — mesure, conformité et sécurité :** limites du banc et avis d’experts avant toute promesse produit.
- **R08/R17 — données et participants :** pas de collecte ou bêta sans finalités, minimisation, information et contrôle adaptés.
- **R18 — supports fictifs :** distinguer visiblement exemples pédagogiques et offres réelles.

Le détail et les preuves attendues sont dans [`registre-des-risques.md`](../02-plan-de-management/registre-des-risques.md).

## Échéances et livrables proches

| WBS | Livrable | Échéance Gantt | Point de contrôle |
|---|---|---|---|
| 5.5 | Registre des risques | 15/12/2026 | Les actions sont proposées; les risques restent ouverts tant que les contrôles ne sont pas vérifiés. |
| 5.6 | Budget | 16/12/2026 | Obtenir taux, prix et capacités; séparer estimations et devis. |
| 5.7 | PMP maître | 17/12/2026 | Revue de cohérence avec Gantt et dossiers spécialisés. |
| 5.8 | Communication interne | 18/12/2026 | Valider avant l’éventuelle séance D4. |
| 5.9 | Communication exécutive | 18/12/2026 | Confirmer chiffres, inconnues, options et décision attendue. |
| 5.10 | Revue qualité | 17/12/2026 | Vérifier liens, critères, dates, ressources, risques et budget. |
| 5.11 | D4 — Go/No-Go | 18/12/2026 | Décision du Conseil; report si éléments insuffisants. |

## Remontée d’information

Tout blocage, hypothèse invalidée, dépassement de charge, retard fournisseur ou incident de données doit être consigné rapidement dans Linear et transmis au chef de projet. Proposer l’impact et la preuve disponible; ne pas modifier la baseline sans arbitrage.

## Prochaines étapes

1. Confirmer que le classeur V2.12 est la baseline de l’équipe et que les copies de dépôt sont à jour.
2. Revoir la capacité réelle et le séquencement de D4.
3. Vérifier les livrables 5.5 à 5.10 avec leurs auteurs fonctionnels.
4. Présenter au Conseil les options, preuves, inconnues et risques avant toute décision.
