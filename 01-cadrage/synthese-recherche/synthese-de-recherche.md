# Synthèse de recherche et opportunités - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 15-12-2026 | Version initiale : grille de validation des hypothèses, opportunités envisagées, priorisation initiale et critères de la décision D1 |
| 1.1     | 15-12-2026 | Ajout des résultats de la recherche documentaire (sources secondaires), avec tableaux et graphiques ; grille de validation complétée en conséquence |

Ce document correspond à la tâche 2.4 du [Gantt](../../02-plan-de-management/gantt.xlsx), menée par l'UX researcher et l'analyste marché. Il croise les résultats des trois analyses du [plan de recherche](../plan-de-recherche.md) et prépare le point de décision **D1 — Désirabilité** de la [feuille de route](../feuille-de-route.md).

La version 1.1 intègre les résultats de la **recherche documentaire** : études publiques, statistiques officielles, rapports de marché et relevés de prix. Ces sources secondaires étayent ou fragilisent les hypothèses, mais ne remplacent pas la recherche primaire (entretiens et questionnaire auprès des foyers), qui reste à mener. Chaque résultat indique sa source et son année.

---

## 1. Sources croisées

| Analyse | Tâche | Livrables utilisés dans la synthèse | État |
|---|---|---|---|
| Étude de marché | 2.1 | Taille du marché, ventes en France, prix, contexte réglementaire | Recherche documentaire réalisée (section 2) |
| Analyse concurrentielle | 2.2 | Benchmark des offres et des prix | Recherche documentaire réalisée (section 3) |
| Recherche utilisateur | 2.3 | Entretiens, questionnaire, personas, fonctionnalités priorisées | Études publiques uniquement (section 2.2) ; recherche primaire à mener |

---

## 2. Résultats de l'étude de marché

### 2.1 Le gaspillage alimentaire à domicile

![Gaspillage alimentaire à domicile en France](img/gaspillage-domicile.png)

| Indicateur | Valeur | Source |
|---|---|---|
| Déchets alimentaires en France (toute la chaîne) | 142 kg par habitant en 2023, contre 130 kg en moyenne dans l'Union européenne | SDES, 2023 |
| Part comestible de ces déchets (gaspillage) | 3,8 millions de tonnes, soit près de 40 % des déchets alimentaires | SDES, 2023 |
| Gaspillage à domicile | Environ 29 kg par habitant et par an, dont 7 kg d'aliments encore emballés | ADEME |
| Effet d'un accompagnement des foyers | De 25,5 kg à 10,4 kg par personne et par an (- 59 %) chez 243 foyers témoins | ADEME |
| Gaspillage lié aux dates | Jusqu'à 10 % des 88 millions de tonnes de déchets alimentaires de l'Union européenne | Commission européenne, 2018 |
| Compréhension des dates | Moins de la moitié des consommateurs distinguent DLC et DDM | Commission européenne, 2021 |

**Enseignements**

- Les 7 kg d'aliments jetés **encore emballés** correspondent directement à des produits oubliés ou périmés : c'est la cible d'un inventaire avec alertes de dates.
- L'opération « foyers témoins » montre qu'un foyer qui suit ce qu'il jette réduit fortement son gaspillage. Un outil de suivi a donc un levier réel, à condition d'être utilisé.
- La confusion entre DLC et DDM est documentée à l'échelle européenne. Afficher clairement le type de date est une source de valeur en soi.

### 2.2 Équipement et intérêt des foyers

![Équipement et intérêt pour la maison connectée](img/adoption-maison-connectee.png)

| Indicateur | Valeur | Source |
|---|---|---|
| Internautes utilisant des appareils connectés pour la maison | 36 % | Insee, 2024 |
| Personnes possédant au moins un objet connecté | 40 % | Baromètre du numérique, 2025 |
| Foyers sans aucun objet connecté | 14 % (19 % en 2022) | Enquête Rothelec, 8 400 foyers, 2025 |
| Personnes favorables à une maison entièrement connectée | 65 % (63 % en 2022) | Enquête Rothelec, 2025 |
| Intérêt pour un réfrigérateur connecté | Près d'une personne sur dix | Baromètre Qualitel-Ipsos (3 400 personnes) |
| Intention d'achat aux États-Unis | Environ 10 % des adultes ; intérêt plus fort chez les moins de 40 ans | CivicScience |

**Enseignements**

- Le terrain technologique est favorable : une grande majorité des foyers est équipée ou ouverte à la maison connectée.
- L'intérêt pour le réfrigérateur connecté reste minoritaire (environ un sur dix). Le produit doit donc cibler un segment précis plutôt que le grand public.
- Les études ne comparent pas l'intérêt des foyers déjà équipés et des autres : l'hypothèse H-U2 reste à vérifier par le questionnaire.

### 2.3 Taille du marché

![Estimations de la taille du marché mondial](img/estimations-marche.png)

| Indicateur | Valeur | Source |
|---|---|---|
| Marché mondial du réfrigérateur connecté en 2025 | Entre 0,9 et 8,3 milliards de dollars selon les cabinets | Neuf cabinets d'études, 2025-2026 |
| Croissance annuelle prévue | Entre 7 % et 17,6 % par an selon les cabinets ; toutes les estimations dépassent 5 % | Mêmes sources |
| Part de l'Europe dans le marché mondial | 28 % | Fortune Business Insights |
| Ventes de réfrigérateurs en France | Environ 2,6 millions d'unités par an (dernières données publiques en volume : 2014-2015) | Gifam / GfK |
| Évolution récente en France | - 7 % en 2024, puis stabilisation en 2025 (+ 2 % en volume) | Gifam via IIF |
| Taux d'équipement des ménages en réfrigérateur | 99 % : un marché de renouvellement | Gifam via LSA |

**Enseignements**

- La croissance du marché connecté est confirmée par toutes les sources, mais l'écart entre les estimations (de 1 à 9) rend les chiffres absolus peu fiables. Le SOM doit être construit à partir des ventes françaises, pas des rapports mondiaux.
- Le marché français est un marché de renouvellement stable, autour de 2,5 millions d'appareils par an.

### 2.4 Estimation indicative TAM / SAM / SOM

| Niveau | Hypothèse de calcul | Ordre de grandeur |
|---|---|---|
| **TAM** | Ventes annuelles de réfrigérateurs en France | ≈ 2,5 millions d'unités par an |
| **SAM** | Part des acheteurs intéressés par un réfrigérateur connecté (≈ 10 %) | ≈ 250 000 unités par an |
| **SOM** | Part de marché atteignable par l'entreprise sur ce segment, **hypothèse de l'équipe : 5 %** | ≈ 12 500 unités par an |

Cette estimation combine des sources d'années différentes et une hypothèse de part de marché. Elle donne un ordre de grandeur pour la décision D1, à confirmer par le questionnaire (intention d'achat au prix visé).

---

## 3. Résultats de l'analyse concurrentielle

### 3.1 Offres existantes

| Offre | Type | Fonctions de gestion des aliments | Prix observé | Source |
|---|---|---|---|---|
| Samsung Family Hub | Réfrigérateur américain, écran tactile et caméra | Gestion des aliments et des dates, recettes, liste de courses | 1 631 € à 2 899 € (prix moyen 2 479 €) | Samsung, Bonne-Promo (2025-2026) |
| Bosch / Siemens avec Home Connect | Réfrigérateurs avec caméras intérieures | Photo du contenu à chaque fermeture de porte, rappels de dates, recettes selon le contenu | 749 € (Siemens) et 999 € (Bosch) au lancement | Test-Achats (2017), Bosch, Siemens |
| Liebherr SmartDevice | Module de connexion ajouté au réfrigérateur | Pilotage à distance et alerte de porte ouverte, sans inventaire | 79 € | Vanden Borre |
| Applications anti-gaspillage (FridgeBuddy, MeilleurAvant, Weasyn, Frigo Magic, Check-Eat) | Applications mobiles | Scan du code-barres, alertes de dates, lecture de la date par photo pour certaines, recettes à partir du contenu | Gratuites, avec achats intégrés | App Store, presse |
| Réfrigérateur traditionnel | Référence de prix | Aucune | Prix moyen de 438 € (2018) à 486 € (2021) | Gifam / GfK via LSA |

![Prix observés](img/prix-concurrence.png)

### 3.2 Écosystèmes domotiques

Chaque fabricant utilise sa propre plateforme : Home Connect (Bosch, Siemens, Gaggenau, Neff), SmartThings (Samsung), ThinQ (LG), hOn (Haier), SmartDevice (Liebherr) et ConnectLife (Hisense). Certains modèles sont aussi compatibles avec les assistants vocaux de Google, Amazon ou Apple. Source : Test-Achats.

### 3.3 Enseignements

- **Le haut de gamme est occupé** : les modèles à écran dépassent 1 600 €. Selon Test-Achats, l'inventaire par caméra et intelligence artificielle y reste partiel.
- **La zone intermédiaire n'est pas vide** : des modèles à caméra existent depuis 2017 entre 750 € et 1 000 €. Le positionnement prix seul ne suffit donc pas ; la différenciation doit venir de la fiabilité de l'inventaire.
- **Les applications sont gratuites** : un foyer peut déjà suivre ses dates sans acheter de réfrigérateur. Un abonnement payant est donc difficile à justifier pour les fonctions de base.
- **Faiblesse commune des applications** : la saisie reste à la charge de l'utilisateur après chaque course. Les capteurs et le scan intégrés au réfrigérateur peuvent réduire cet effort.

---

## 4. Grille de validation des hypothèses

| Hypothèse | Indicateur | Seuil | Résultat de la recherche documentaire | Statut |
|---|---|---|---|---|
| **H-U1** — Besoin de réduire le gaspillage et de suivre le contenu | Part du segment qui jette un produit périmé ou oublié au moins une fois par semaine | ≥ 50 % | 29 kg jetés par personne et par an à domicile, dont 7 kg encore emballés (ADEME). Aux États-Unis, plus de trois personnes sur quatre jettent de la nourriture au moins une fois par semaine (enquête Beko, 2023) | Partiellement étayée ; à mesurer sur le segment français (2.3) |
| | Entretiens où l'oubli ou le gaspillage est cité spontanément | ≥ 10 sur 15 à 20 | Pas de donnée secondaire | À vérifier (2.3) |
| **H-U2** — Les foyers équipés sont plus enclins à l'adopter | Intention d'achat des foyers équipés comparée aux autres | Au moins 1,5 fois supérieure | 36 à 40 % des Français sont équipés ; aucune étude ne compare les deux groupes | À vérifier (2.3) |
| **H-U3** — Les fonctions doivent rester simples | Part des interviewés qui citent la saisie comme frein | ≥ 50 % | Les applications existantes demandent une saisie après chaque course, signalée comme contraignante par la presse | Partiellement étayée ; à vérifier (2.3) |
| **H-M1** — Marché en croissance et non saturé | Croissance annuelle du segment | ≥ 5 % par an | Entre 7 % et 17,6 % selon neuf cabinets | **Seuil atteint** (forte dispersion des sources) |
| | Taux d'équipement en réfrigérateur connecté | < 15 % | Pas de chiffre français ; intérêt d'environ une personne sur dix | Partiellement étayée |
| **H-M2** — Positionnement prix intermédiaire disponible | Écart de prix et concurrence dans la fourchette | Écart suffisant, sans concurrent direct | Écart de 450 € à plus de 1 600 € ; mais modèles à caméra entre 750 € et 1 000 € | Partiellement étayée : écart confirmé, fourchette non vide |
| **H-E1** — Marge supérieure au modèle traditionnel | Prix acceptable déclaré par le segment | Dans la fourchette intermédiaire | Pas de donnée secondaire | À vérifier (2.3, puis 3.2) |
| **H-E2** — Revenus récurrents possibles | Part des intéressés prêts à payer un abonnement | ≥ 25 % | Applications concurrentes gratuites avec achats intégrés | **Signal défavorable** ; à vérifier (2.3) |
| **H-T2** — Intégration aux écosystèmes domotiques | Écosystèmes pris en charge par les concurrents | Liste établie | Six plateformes propres aux fabricants, plus les assistants vocaux | **Seuil atteint** |

---

## 5. Opportunités

| Code | Opportunité | Appui de la recherche documentaire | Force |
|---|---|---|---|
| O1 | Inventaire fiable avec quantités partielles et lots | 7 kg d'aliments emballés jetés par personne et par an ; inventaire concurrent partiel | Forte |
| O2 | Saisie simplifiée (scan, lecture de la date) | Saisie manuelle = frein des applications ; codes 2D porteurs de dates attendus en caisse fin 2027 (section 6) | Forte |
| O3 | Alertes en distinguant DLC et DDM | Jusqu'à 10 % du gaspillage européen lié aux dates ; moins de la moitié des consommateurs les distinguent | Forte |
| O4 | Recettes et menu selon le stock | Déjà proposé par les concurrents et les applications | Moyenne : attendu, peu différenciant |
| O5 | Nutrition et Nutri-Score | Données présentes pour environ un tiers des produits seulement (section 6) | Faible |
| O6 | Température par zone | Pas de donnée sur l'attente des utilisateurs | À vérifier |
| O7 | Import des courses en ligne | Pas d'accès public documenté aux commandes des enseignes | Faible ; reportée |

---

## 6. Enseignements pour la faisabilité

Ces éléments sont transmis au [rapport de faisabilité](rapport-de-faisabilite.md).

![Couverture des données dans Open Food Facts](img/open-food-facts.png)

- **Catalogue produit** : Open Food Facts compte environ 3,9 millions de produits, dont près d'un million vendus en France. Seuls 1,3 million ont un Nutri-Score. La licence ouverte (ODbL) autorise l'usage commercial, à condition de citer la source et de partager les améliorations de la base sous la même licence.
- **Lecture des dates** : l'initiative GS1 Sunrise 2027 vise à ce que les caisses lisent les codes 2D d'ici fin 2027. Ces codes peuvent contenir le lot et la date limite. Le nombre d'emballages concernés au moment du lancement reste à mesurer.
- **Réglementation** : les exigences de cybersécurité des équipements radio s'appliquent depuis le 1er août 2025, et le Cyber Resilience Act à partir du 11 décembre 2027.

---

## 7. Priorisation

| Priorité | Fonctionnalités | Justification |
|---|---|---|
| **Must** | Inventaire fiable, quantités partielles et lots, distinction DLC / DDM, alertes de dates | Répond au gaspillage d'aliments emballés et à la confusion des dates ; différencie des concurrents |
| **Should** | Scan du code-barres avec catalogue, recettes avec portions ajustables, menu de la semaine | Valeur attendue, déjà présente chez les concurrents |
| **Could** | Lecture de la date (code 2D, OCR), température par zone | Dépend de la faisabilité (phase 4) |
| **Won't** (première version) | Nutrition et Nutri-Score, import des commandes drive, recettes générées par IA | Données incomplètes, accès non documenté, complexité |

Par rapport à la version 1.0, la nutrition passe de Could à Won't, faute de données suffisantes.

---

## 8. Critères de la décision D1 — Désirabilité

La décision D1 est favorable si les trois conditions suivantes sont réunies :

| Condition | Seuil | État après la recherche documentaire |
|---|---|---|
| **Besoin confirmé** | H-U1 atteint ses deux seuils sur au moins un segment prioritaire | Partiellement étayé ; questionnaire et entretiens nécessaires |
| **Fonctionnalités confirmées** | Au moins trois fonctionnalités Must ou Should jugées utiles par la majorité du segment | À vérifier (2.3) |
| **Marché suffisant** | SOM ≥ 10 000 unités par an | Estimation indicative ≈ 12 500 unités, à confirmer |

| Situation | Décision |
|---|---|
| Les trois conditions sont réunies | Passage à l'idéation (étape 5, tâche 3.1) |
| Besoin confirmé, mais sur un segment trop petit | Retour à l'étude de marché (étape 2) avec d'autres segments |
| Besoin non confirmé sur aucun segment | Arrêt du projet, présenté au sponsor |

**Points à vérifier en priorité par la recherche primaire** : l'intention d'achat au prix intermédiaire (H-E1, H-M2), le consentement à payer un abonnement (H-E2) et l'intérêt des foyers déjà équipés (H-U2).

---

## 9. Sources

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
