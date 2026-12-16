# Synthèse de recherche et opportunités - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 15-12-2026 | Version initiale : grille de validation des hypothèses, opportunités envisagées, priorisation initiale et critères de la décision D1 |
| 1.1     | 15-12-2026 | Ajout des résultats de la recherche documentaire (sources secondaires), avec tableaux et graphiques ; grille de validation complétée en conséquence |
| 1.2     | 16-12-2026 | Document synthétisé : sections fusionnées, enseignements resserrés. Décision D1 enregistrée comme go conditionnel, faute de recherche primaire |

Ce document correspond à la tâche 2.4 du [Gantt](../../02-plan-de-management/gantt.xlsx), menée par l'UX researcher et l'analyste marché. Il croise les résultats des trois analyses du [plan de recherche](../plan-de-recherche.md) et prépare le point de décision **D1 — Désirabilité** de la [feuille de route](../feuille-de-route.md).

**Nature des données.** Seule la recherche documentaire a été réalisée : études publiques, statistiques officielles, rapports de marché et relevés de prix. La recherche primaire (entretiens et questionnaire auprès des foyers) est décrite dans le plan de recherche mais n'a pas été menée. Les résultats ci-dessous étayent ou fragilisent les hypothèses, sans les valider définitivement.

| Analyse | Tâche | État |
|---|---|---|
| Étude de marché | 2.1 | Recherche documentaire réalisée (section 1) |
| Analyse concurrentielle | 2.2 | Recherche documentaire réalisée (section 2) |
| Recherche utilisateur | 2.3 | Études publiques uniquement ; entretiens et questionnaire à mener |

---

## 1. Marché et besoin

![Gaspillage alimentaire à domicile en France](img/gaspillage-domicile.png)

![Équipement et intérêt pour la maison connectée](img/adoption-maison-connectee.png)

| Thème | Donnée clé | Source |
|---|---|---|
| Gaspillage à domicile | Environ 29 kg par habitant et par an, dont 7 kg d'aliments encore emballés | ADEME |
| Effet d'un suivi | De 25,5 kg à 10,4 kg par personne et par an (- 59 %) chez 243 foyers témoins | ADEME |
| Dates de consommation | Jusqu'à 10 % du gaspillage européen lié aux dates ; moins de la moitié des consommateurs distinguent DLC et DDM | Commission européenne, 2018 et 2021 |
| Maison connectée | 36 à 40 % des Français utilisent au moins un objet connecté ; 65 % sont favorables à une maison connectée | Insee 2024, Baromètre du numérique 2025, Rothelec 2025 |
| Intérêt pour le produit | Près d'une personne sur dix intéressée par un réfrigérateur connecté | Qualitel-Ipsos, CivicScience |
| Marché mondial | 0,9 à 8,3 milliards de dollars en 2025, croissance de 7 % à 17,6 % par an selon neuf cabinets | Rapports de marché 2025-2026 |
| Marché français | Environ 2,5 millions de réfrigérateurs vendus par an, taux d'équipement de 99 % : un marché de renouvellement | Gifam / GfK |

![Estimations de la taille du marché mondial](img/estimations-marche.png)

**Estimation indicative du marché adressable**

| Niveau | Hypothèse de calcul | Ordre de grandeur |
|---|---|---|
| TAM | Ventes annuelles de réfrigérateurs en France | ≈ 2,5 millions d'unités par an |
| SAM | Acheteurs intéressés par un réfrigérateur connecté (≈ 10 %) | ≈ 250 000 unités par an |
| SOM | Part de marché atteignable, hypothèse de l'équipe : 5 % | ≈ 12 500 unités par an |

**Enseignements**

- Les 7 kg d'aliments jetés encore emballés sont la cible directe d'un inventaire avec alertes de dates, et l'opération « foyers témoins » montre qu'un suivi réduit fortement le gaspillage.
- La confusion entre DLC et DDM est documentée : afficher le type de date apporte une valeur en soi.
- L'intérêt pour le produit reste minoritaire, le produit doit donc cibler un segment précis. L'écart entre les estimations mondiales (de 1 à 9) impose de construire le SOM à partir des ventes françaises.

---

## 2. Concurrence

![Prix observés](img/prix-concurrence.png)

| Offre | Fonctions de gestion des aliments | Prix observé |
|---|---|---|
| Samsung Family Hub (écran et caméra) | Gestion des dates, recettes, liste de courses | 1 631 € à 2 899 € |
| Bosch / Siemens Home Connect (caméras) | Photo du contenu, rappels de dates, recettes | 749 € à 999 € au lancement |
| Liebherr SmartDevice (module) | Pilotage à distance, sans inventaire | 79 € |
| Applications anti-gaspillage (FridgeBuddy, Weasyn, Frigo Magic…) | Scan, alertes de dates, recettes | Gratuites, achats intégrés |
| Réfrigérateur traditionnel | Aucune | 438 € à 486 € en moyenne |

Chaque fabricant utilise sa propre plateforme domotique (Home Connect, SmartThings, ThinQ, hOn, SmartDevice, ConnectLife), parfois compatible avec les assistants vocaux.

**Enseignements**

- Le haut de gamme est occupé, et la zone intermédiaire (750 € à 1 000 €) compte déjà des modèles à caméra : la différenciation doit venir de la fiabilité de l'inventaire, pas du prix seul.
- Les applications gratuites rendent un abonnement difficile à justifier pour les fonctions de base.
- Leur faiblesse commune, la saisie manuelle après chaque course, est une opportunité pour un scan intégré au réfrigérateur.

---

## 3. Grille de validation des hypothèses

| Hypothèse | Seuil | Résultat de la recherche documentaire | Statut |
|---|---|---|---|
| **H-U1** — Besoin de réduire le gaspillage | ≥ 50 % du segment jette un produit périmé ou oublié chaque semaine ; ≥ 10 entretiens sur 15 à 20 citent le gaspillage | 7 kg d'aliments emballés jetés par personne et par an ; plus de trois Américains sur quatre jettent chaque semaine | Partiellement étayée |
| **H-U2** — Les foyers équipés sont plus enclins à l'adopter | Intention d'achat au moins 1,5 fois supérieure | Aucune étude ne compare les deux groupes | À vérifier |
| **H-U3** — Les fonctions doivent rester simples | ≥ 50 % citent la saisie comme frein | Saisie des applications jugée contraignante par la presse | Partiellement étayée |
| **H-M1** — Marché en croissance et non saturé | Croissance ≥ 5 % par an ; équipement < 15 % | Croissance de 7 % à 17,6 % ; pas de taux d'équipement français | Seuil de croissance atteint |
| **H-M2** — Positionnement prix intermédiaire disponible | Écart de prix, sans concurrent direct | Écart confirmé, mais modèles à caméra entre 750 € et 1 000 € | Partiellement étayée |
| **H-E1** — Marge supérieure au modèle traditionnel | Prix acceptable dans la fourchette intermédiaire | Pas de donnée secondaire | À vérifier |
| **H-E2** — Revenus récurrents possibles | ≥ 25 % prêts à payer un abonnement | Applications concurrentes gratuites | Signal défavorable |
| **H-T2** — Intégration aux écosystèmes domotiques | Liste des écosystèmes établie | Six plateformes, plus les assistants vocaux | Seuil atteint |

---

## 4. Opportunités et priorisation

| Priorité | Opportunité | Appui | Force |
|---|---|---|---|
| **Must** | O1 — Inventaire fiable avec quantités partielles et lots | 7 kg d'aliments emballés jetés ; inventaire concurrent partiel | Forte |
| **Must** | O3 — Alertes distinguant DLC et DDM | Confusion des dates documentée | Forte |
| **Should** | O2 — Scan du code-barres avec catalogue | Saisie manuelle, frein principal des applications | Forte |
| **Should** | O4 — Recettes et menu selon le stock | Attendu, déjà proposé par les concurrents | Moyenne |
| **Could** | O2 — Lecture de la date (code 2D, OCR) ; O6 — Température par zone | Dépend de la faisabilité (phase 4) ; attente non mesurée | À vérifier |
| **Won't** | O5 — Nutrition ; O7 — Import des courses en ligne ; recettes générées par IA | Données incomplètes, accès non documenté, complexité | Faible |

---

## 5. Enseignements pour la faisabilité

Ces éléments alimentent l'étude de faisabilité (étape 7 de la [feuille de route](../feuille-de-route.md)).

![Couverture des données dans Open Food Facts](img/open-food-facts.png)

- **Catalogue produit** : Open Food Facts recense environ 3,9 millions de produits, dont près d'un million vendus en France. La licence ODbL autorise l'usage commercial, sous réserve de citer la source et de partager les améliorations.
- **Lecture des dates** : l'initiative GS1 Sunrise 2027 généralise les codes 2D en caisse d'ici fin 2027, codes qui peuvent contenir le lot et la date limite.
- **Réglementation** : la cybersécurité des équipements radio est exigée depuis le 1er août 2025, le Cyber Resilience Act s'applique à partir du 11 décembre 2027.

---

## 6. Décision D1 — Désirabilité

| Condition | Seuil | État |
|---|---|---|
| Besoin confirmé | H-U1 atteint ses deux seuils sur au moins un segment prioritaire | Partiellement étayé |
| Fonctionnalités confirmées | Au moins trois fonctionnalités Must ou Should jugées utiles par la majorité du segment | Non vérifié |
| Marché suffisant | SOM ≥ 10 000 unités par an | Estimation indicative ≈ 12 500 unités |

| Situation | Décision |
|---|---|
| Les trois conditions sont réunies | Go : passage à l'idéation (tâche 3.1) |
| Conditions étayées par la recherche documentaire seulement | **Go conditionnel** : passage à l'idéation, hypothèses non vérifiées suivies jusqu'aux résultats de la recherche primaire |
| Besoin confirmé, mais sur un segment trop petit | Retour à l'étude de marché avec d'autres segments |
| Besoin non confirmé sur aucun segment | Arrêt du projet, présenté au sponsor |

**Décision retenue : go conditionnel.** Les données secondaires étayent le besoin et la taille du marché, sans les confirmer sur le segment visé. Le projet passe à l'idéation, et la décision est réexaminée dès que la recherche primaire (tâche 2.3) livre ses résultats.

Hypothèses à confirmer en priorité :

| Hypothèse | Point à vérifier | Méthode |
|---|---|---|
| H-U1 | Fréquence du gaspillage sur le segment français | Questionnaire, entretiens |
| H-U2 | Intérêt des foyers déjà équipés comparé aux autres | Questionnaire |
| H-E1, H-M2 | Intention d'achat au prix intermédiaire | Questionnaire |
| H-E2 | Consentement à payer un abonnement | Questionnaire |

Le risque qu'un de ces résultats infirme la désirabilité est suivi dans le [registre des risques](../../02-plan-de-management/registre-des-risques.md).

---

## 7. Sources

| Source | Données utilisées |
|---|---|
| [SDES — Déchets alimentaires en France et dans l'UE en 2023](https://www.statistiques.developpement-durable.gouv.fr/dechets-alimentaires-en-france-et-dans-lunion-europeenne-en-2023) | Déchets et gaspillage alimentaires par habitant |
| [ADEME — Infographie gaspillage alimentaire](https://famillesrurales.org/www/sites/multisite.famillesrurales.org._www/files/ckeditor/actualites/fichiers/ADEME_Infographie-Gaspillage%20alimentaire_BAT.pdf) | Gaspillage à domicile, foyers témoins |
| [Commission européenne — Date marking and food waste (2018)](https://food.ec.europa.eu/food-safety-news-0/study-food-waste-better-use-and-understanding-date-marking-could-reduce-problem-2018-02-26_en) | Part du gaspillage liée aux dates |
| [Euronews — Date labels (2021)](https://www.euronews.com/2021/06/22/10-of-europe-s-food-waste-could-be-avoided-with-better-labelling) | Compréhension des dates |
| [Insee — Objets connectés et équipements](https://www.insee.fr/fr/statistiques/8616819) | Usage des appareils connectés pour la maison |
| [Selectra — Baromètre du numérique 2025](https://selectra.info/telecom/actualites/marche/objets-connectes-4-francais-sur-10-deja-accros-et-vous) | Possession d'objets connectés |
| [Batiweb — Enquête Rothelec 2025](https://www.batiweb.com/actualites/smart-home/maisons-connectees-la-domotique-seduit-de-plus-en-plus-les-francais-46464) et [MonImmeuble](https://monimmeuble.com/?p=101699) | Attrait pour la maison connectée |
| [Xpair — Baromètre Qualitel-Ipsos](https://conseils.xpair.com/agenda_news/barometre-qualitel-objets-connectes-maison.htm) | Intérêt pour le réfrigérateur connecté |
| [CivicScience — Smart fridges](https://civicscience.com/?p=25184) | Intention d'achat aux États-Unis |
| [Beko via KBB (2023)](https://kbbonline.com/?p=91717) | Fréquence du gaspillage aux États-Unis |
| Mordor Intelligence, The Business Research Company, Maximize Market Research, Global Market Insights, VPA Research, Fortune Business Insights, LP Information, 360iResearch | Taille et croissance du marché mondial (résumés publics) |
| [IIF — Ventes de réfrigérateurs en France 2015](https://iifiir.org/en/news/refrigerator-sales-rise-in-2015-in-france), [2025](https://iifiir.org/en/news/france-sales-of-household-refrigerators-stabilise-in-2025-after-two-years-of-setback) ; [Moneyvox (2024)](https://www.moneyvox.fr/energie/actualites/102096/voila-pourquoi-les-ventes-de-radiateurs-et-de-seche-linges-ont-bondi-en-2024) | Ventes de réfrigérateurs en France |
| [LSA — Prix moyen 2018](https://www.lsa-conso.fr/coup-de-froid-sur-les-refrigerateurs,309191), [2021](https://www.lsa-conso.fr/le-gros-electromenager-a-la-fete,389796) | Prix moyen d'un réfrigérateur |
| [Bonne-Promo — Samsung RS6HDG883EB1](https://www.bonne-promo.com/prix/13115/samsung-rs6hdg883eb1-rn-frign-rateur-americain) | Prix du Samsung Family Hub |
| [Test-Achats — Siemens KG36NHI32](https://www.test-achats.be/electromenager/refrigerateurs/premiere-impression/siemenskg36nhi32), [frigos connectés](https://www.test-achats.be/electromenager/refrigerateurs/news/frigos-connectes-vraiment-interessant-ou-pas) | Prix des modèles à caméra, écosystèmes, limites de l'inventaire |
| [Bosch — Home Connect](https://www.bosch-home.com/ch/fr/special/home-connect-overview/products), [Siemens — Conservation intelligente](https://www.siemens-home.bsh-group.com/fr/inspiration-siemens/innovation/home-connect/cas-usage/conservation-intelligente) | Fonctions des modèles à caméra |
| [Vanden Borre — Liebherr SmartDeviceBox](https://www.vandenborre.be/fr/accessoires-froid/smartdevicebox) | Prix du module de connexion |
| App Store : [FridgeBuddy](https://apps.apple.com/FR/app/id1500190823), [Weasyn My Kitchen](https://apps.apple.com/fr/app/weasyn-my-kitchen/id1296234899) ; [Carenews](https://www.carenews.com/fr/news/7-applis-qui-luttent-contre-le-gaspillage-alimentaire) ; [DH](https://www.dhnet.be/lifestyle/relations/2018/02/20/quelques-applications-hyper-pratiques-pour-lutter-contre-le-gaspillage-alimentaire-CKNKOYZADRG3XAXGZH7HJDUORU/) | Applications concurrentes |
| [Open Food Facts — Alimining (2025)](https://alimining.sciencesconf.org/data/pages/2025_09_30_Open_Food_Facts_Alimining_Toulouse_3.pdf), [HelloAsso](https://www.helloasso.com/associations/open-food-facts), [data.gouv.fr](https://www.data.gouv.fr/datasets/open-products-facts/discussions) | Couverture et licence du catalogue |
| [GS1 — Sunrise 2027](https://gs1.org/sites/gs1/files/2024-06/global-industry-endorsement-statement-qr-codes-with-gs1-standards.pdf) | Codes 2D en caisse |
| [Commission européenne — Cyber Resilience Act](https://digital-strategy.ec.europa.eu/en/node/11164) ; [GOV.UK — Règlement (UE) 2022/30](https://www.gov.uk/government/publications/radio-equipment-regulations-2017/regulation-eu-202230-factsheet) | Calendrier réglementaire |