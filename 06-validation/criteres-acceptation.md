# Critères d’acceptation — Smart Fridge

**Version de travail :** 1.0 — alignée sur le Gantt V2.12 daté du 15/12/2026\
**Statut :** critères proposés pour revue; aucun essai ni jalon n’est déclaré réussi sans preuve.

## Règles d’application

- Linear porte le statut et l’échéance des tâches; les preuves restent dans le dépôt ou sont liées au ticket.
- Un critère est « vérifié » seulement si la méthode, le résultat observé, la date, la personne qui vérifie et la preuve sont consignés.
- Les dates de fin Gantt utilisées dans Linear ne prouvent pas que le travail a été réalisé.
- Les phases 6 à 9 sont conditionnelles à une décision Go explicite au jalon 5.11 (D4, planifié le 18/12/2026). HP-14 fixe D4 au 18/12/2026; toute modification requiert une décision formelle de changement avant le jalon.
- Les seuils produit qui dépendent d’études utilisateurs, de normes ou de décisions de conception restent « à définir »; ils ne sont pas inventés dans ce document.

## Niveau 1 — Acceptation du dossier de management

| ID | Critère vérifiable | Méthode / preuve attendue | État au 15/12/2026 |
|---|---|---|---|
| DOC-01 | L’arborescence suit les six dossiers français définis dans `AGENTS.md` et les liens internes pointent vers des fichiers existants. | Parcours de liens Markdown et inspection de l’arborescence; rapport de contrôle. | Partiel; anciens chemins présents dans des documents. |
| DOC-02 | Le cadrage distingue faits, hypothèses, propositions et exclusions; l’étude prépare une décision sans promettre un produit réalisé. | Revue de `01-cadrage/document-de-cadrage.md` et de la feuille de route. | À confirmer par revue d’équipe. |
| DOC-03 | Le Gantt correspond au classeur version 2.12; phases, dépendances, dates, charges, réserves et jalons sont repris sans modifier les formules. | Vérifier classeur `02-plan-de-management/gantt.xlsx`, les tickets WBS 1–10 et la trace de version. | Classeur v2.12 détecté; tickets Gantt actualisés; revue du chemin critique à faire. |
| DOC-04 | Les profils et ressources reprennent les rôles et quantités du Gantt sans transformer des rôles en affectations nominatives. | Comparer `profils-et-competences.md` et `liste-des-ressources.md` aux lignes WBS. | À vérifier; noms de fichiers et liens à harmoniser. |
| DOC-05 | Le budget sépare avant/après D4, investissement/récurrent, coûts internes/externes, estimations/devis, et recalcule ses totaux. | Recalcul indépendant des tableaux; sources datées ou mention « à chiffrer ». | À compléter; aucun budget approuvé. |
| DOC-06 | Les 18 risques ont un pilote fonctionnel, action, déclencheur, preuve attendue, état et exposition résiduelle; aucun risque n’est clos sans preuve. | Revue du registre et traçabilité vers tâches Linear et journal des décisions. | 18 identifiés; 0 contrôle déclaré vérifié; 0 risque clos. |
| DOC-07 | Toute décision de gouvernance possède un ID unique, un décideur, les options, une justification, les conséquences et un état de validation. | Revue de `journal-des-decisions.md` et correspondance registre/tickets. | D-2026-12-15-01/02 proposés; validation humaine à confirmer. |
| DOC-08 | Les communications interne et exécutive exposent les incertitudes et n’annoncent pas de résultats de recherche non réalisés. | Relecture croisée avec cadrage, recherche, budget et risques. | À finaliser avant D4. |
| DOC-09 | Le dossier de décision D4 présente résultats disponibles, limites, budget à autoriser, risques ouverts, options et décision attendue. | Liste de contrôle D4, annexes et compte rendu signé. | Non prêt à déclarer; date planifiée 18/12/2026. |

## Niveau 2 — Acceptation de la preuve de concept technique

La portée de référence est le banc indépendant ESP32 + DS18B20 + Wi-Fi. Le choix HTTP/MQTT demeure ouvert jusqu’à décision et justification. Il ne s’agit pas d’un produit industriel.

| ID | Critère | Vérification | Preuve | État |
|---|---|---|---|---|
| POC-01 | Le montage est alimenté en USB basse tension et n’est raccordé ni à un réfrigérateur réel, ni au circuit frigorifique, ni au 230 V. | Inspection visuelle et schéma de câblage. | Photo datée et schéma. | Non exécuté / à confirmer. |
| POC-02 | Une mesure réelle exploitable du DS18B20 est reçue et distinguée d’une donnée simulée. | Comparaison avec instrument de référence disponible; consigner conditions et écart observé sans revendiquer une calibration certifiée. | Journal de mesures et configuration. | Non exécuté. |
| POC-03 | Les mesures valides atteignent l’interface par le transport choisi et la date/heure de réception est visible. | Essai bout en bout avec Wi-Fi et serveur local/de test documenté. | Captures/logs expurgés de secrets. | Non exécuté. |
| POC-04 | Un seuil configurable déclenche une alerte; le retour sous seuil restaure l’état suivant la règle définie. | Essai au-dessus puis au-dessous du seuil. | Journal d’événements et capture. | Non exécuté. |
| POC-05 | Absence de sonde, valeur invalide, perte réseau et redémarrage sont signalés sans présenter une mesure périmée comme actuelle. | Tests T04–T08 du plan de test. | Résultats pass/fail et logs. | Non exécuté. |
| POC-06 | Le montage et la démonstration peuvent être reproduits à partir d’une procédure d’installation et de configuration expurgée de secrets. | Reprise par une seconde personne sur matériel disponible. | Procédure et fiche de reproduction. | Non exécuté. |

## Niveau 3 — Acceptation conditionnelle du futur produit

Ces exigences ne sont pas des critères de la preuve de concept. Elles ne s’appliquent qu’après D4, cadrage détaillé et définition des seuils avec utilisateurs et experts.

| ID | Exigence à cadrer | Vérification attendue après décision Go | Seuil / preuve à définir avant test |
|---|---|---|---|
| PROD-01 | Inventaire et identification (scan, caméra ou saisie assistée) avec confirmation des cas incertains. | Essais sur produits, emballages, éclairages et angles représentatifs; mesure faux positifs/négatifs. | Seuil d’erreur et jeu de test approuvés; inconnus marqués comme inconnus. |
| PROD-02 | Quantités, unités et sorties partielles. | Essais de lots ouverts, mesures, conversions et corrections utilisateur. | Tolérances et règle d’incrément/décrément à définir; aucune déduction silencieuse incertaine. |
| PROD-03 | DLC/DDM, rappels et alertes. | Vérifier saisie, fuseau/heure, modification, notification et désactivation. | Règles d’alerte et source de date à définir; pas de garantie de sécurité alimentaire. |
| PROD-04 | Température et défauts capteur. | Calibration et essais environnementaux représentatifs par personnes compétentes. | Plage, précision, positionnement et tolérances à définir; mesures ne valent pas diagnostic sanitaire. |
| PROD-05 | Recettes, portions, stocks et liste de courses. | Essais de cohérence des unités, quantités restantes, substitutions et corrections. | Règles produit et qualité des données à définir par recherche. |
| PROD-06 | Données, comptes et sécurité. | Modèle de menace, contrôle d’accès, chiffrement, suppression, mises à jour et essais sécurité. | Revue DPO/juridique et spécialiste cyber exigée; exigences applicables à qualifier. |
| PROD-07 | Interface utilisateur et accessibilité. | Tests de tâches représentatives avec utilisateurs recrutés selon protocole approuvé. | Taux de réussite et seuils après étude utilisateur; aucune donnée utilisateur fictive présentée comme résultat. |
| PROD-08 | Réparabilité, support, garantie, conformité et production. | Revues industrielles, offres réelles, dossier de conformité et plan SAV. | Critères, coûts, volumes et normes applicables à confirmer avant jalons 8–9. |

## Traçabilité

- WBS 5.10 : revue qualité et critères d’acceptation.
- WBS 5.11 / Linear JEA-42 : D4, décision humaine Go/No-Go.
- WBS 4.1 : étude technique et banc d’essai.
- WBS 7.5 : intégration et tests système, conditionnels après Go.
- WBS 7.6 : bêta, conditionnelle et soumise à protocole/approbations.
- Les risques associés et leurs traitements figurent dans [`registre-des-risques.md`](../02-plan-de-management/registre-des-risques.md).
