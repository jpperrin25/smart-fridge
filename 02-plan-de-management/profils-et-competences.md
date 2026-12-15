# Profils et compétences - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 30-11-2026 | Version initiale |
| 1.1     | 15-12-2026 | Alignement sur le Gantt V2 (version 2.12) : tâches et effectifs par profil, rubrique « Soft skills », rubrique « Collaborations » précisée, méthodes alignées sur le plan de recherche |

Ce document définit les profils professionnels nécessaires à la conduite du projet Smart Fridge. Pour chaque profil, il précise la mission, les responsabilités, les compétences techniques, les soft skills, les tâches du [Gantt](gantt.xlsx), les collaborations et la contribution à la réussite du projet.

Les profils correspondent à des **fonctions professionnelles**, pas à des personnes nommées. Les ressources matérielles associées sont décrites dans la [liste des ressources](liste-des-ressources.md).

---

## 1. Organisation de l'équipe

Les 17 profils opérationnels sont répartis en cinq pôles. Ils représentent un effectif total de **25 personnes**, certains profils étant mobilisés à plusieurs sur une même tâche (hypothèse HP-15 du Gantt).

| Pôle | Profils | Effectif |
|---|---|---|
| Pilotage et produit | Chef de projet, Product manager | 2 |
| Études et expérience utilisateur | Analyste marché, UX researcher, UX/UI designer | 3 |
| Architecture et ingénierie | Architecte IoT, Ingénieur électronique (×2), Ingénieur industrialisation (×3), Acheteur, Expert cybersécurité, Ingénieur conformité | 9 |
| Développement et qualité | Développeur embarqué (×2), Développeur backend (×2), Développeur mobile (×2), Ingénieur QA (×3) | 9 |
| Déploiement commercial et accompagnement | Responsable marketing, Responsable support | 2 |

### Origine des profils

Conformément à l'hypothèse HP-10 du Gantt :

- les **développeurs** (embarqués, backend, mobiles) et les **ingénieurs QA**, soit 9 personnes, sont recrutés ou contractualisés après la décision go / no-go (tâche 6.1, 8 semaines) ;
- les **16 autres personnes** sont des salariés de l'entreprise, mobilisés sur le projet selon le planning.

### Gouvernance

Le sponsor et le conseil d'administration ne font pas partie des 17 profils opérationnels.

- Le **sponsor** valide le cadrage (1.5), les points de décision D1 à D3 et les jalons « Prêt pour la production » (8.5) et « Prêt à commercialiser » (9.5).
- Le **conseil d'administration** prend la décision go / no-go (D4, tâche 5.11).

---

## 2. Principes de mobilisation

### Avant la décision go / no-go

Les profils sont mobilisés pour étudier le marché et les besoins des utilisateurs, définir la proposition de valeur, évaluer la faisabilité, définir le périmètre du MVP et préparer le dossier de décision (phases 1 à 5).

### Banc d'essai

La faisabilité technique est vérifiée par une preuve de concept réalisée sur un banc d'essai indépendant (tâche 4.1). Le banc reproduit la chaîne **capteur → ESP32 → Wi-Fi → application → visualisation et alerte**. Le choix entre HTTP et MQTT y est arbitré.

Le banc ne comporte aucun raccordement au secteur 230 V, au compresseur ou au circuit frigorifique d'un appareil réel. Son matériel est détaillé dans la [liste des ressources](liste-des-ressources.md).

### Après une décision favorable

Les phases 6 à 9 (conception détaillée, développement, certification, industrialisation et préparation de la commercialisation) dépendent d'une décision go favorable. Les profils qui y interviennent sont décrits pour anticiper les besoins, sans que leur mobilisation soit déjà autorisée.

---

## 3. Fiches des profils

### 3.1 Chef de projet

**Pôle :** Pilotage et produit · **Effectif :** 1 · **Origine :** interne · **Intervention :** transversale, du 26/10/2026 au 17/12/2027

#### Mission

Piloter le projet dans ses dimensions organisationnelles, humaines, temporelles et financières. Garantir la cohérence entre les objectifs, les ressources, les livrables et les décisions de gouvernance.

#### Responsabilités

- Définir et maintenir le cadre de pilotage du projet.
- Organiser les réunions et coordonner les contributeurs.
- Construire et mettre à jour le planning, les ressources et le budget.
- Suivre les risques, les dépendances et les points de blocage.
- Préparer les points de décision.
- Assurer la communication interne et exécutive.
- Piloter le recrutement de l'équipe de développement.
- Maintenir le PMP à jour.

#### Compétences techniques

- Outils de gestion de projet et diagrammes de Gantt.
- Gestion des charges et des ressources.
- Construction et suivi budgétaire.
- Gestion des risques.
- Gestion documentaire et outils collaboratifs.

#### Soft skills

- Organisation et sens des priorités.
- Animation d'équipe.
- Communication structurée.
- Capacité de synthèse.
- Prise de décision.

#### Tâches du Gantt

- 1.1 — Réunion de lancement et charte projet.
- 1.2 — Document de cadrage.
- 1.3 — Plan de recherche.
- 1.4 — Feuille de route.
- 5.2 — Diagramme de Gantt mis à jour.
- 5.4 — Liste des ressources.
- 5.6 — Proposition de budget.
- 5.7 — Document maître du PMP.
- 5.8 — Communication interne à l'équipe projet.
- 5.9 — Communication exécutive au conseil d'administration.
- 6.1 — Constitution de l'équipe de développement.
- 6.5 — Communication interne : lancement du développement.
- 9.4 — Réserve pour imprévus (arbitrage de son utilisation).
- 10.1 — Suivi, comités de pilotage, revue des risques et mise à jour du PMP.

#### Collaborations

- **Sponsor et conseil d'administration** : présentation des dossiers de décision D1 à D4 et des jalons.
- **Product manager** : arbitrage entre périmètre, délais et budget ; revue qualité des livrables (5.10).
- **Ensemble des profils** : suivi de l'avancement et remontée des risques en comité de pilotage (10.1).

#### Contribution à la réussite

Assurer la maîtrise du projet et fournir à la gouvernance des informations fiables pour décider.

---

### 3.2 Product manager

**Pôle :** Pilotage et produit · **Effectif :** 1 · **Origine :** interne · **Intervention :** phases 3 et 5

#### Mission

Garantir la cohérence entre les besoins des utilisateurs, la proposition de valeur, les objectifs économiques et les fonctionnalités du produit.

#### Responsabilités

- Formaliser la proposition de valeur et le modèle économique.
- Prioriser les fonctionnalités et définir le périmètre du MVP.
- Rédiger le cahier des charges fonctionnel.
- Rédiger les profils et compétences et le registre des risques.
- Conduire la revue qualité des livrables du PMP.

#### Compétences techniques

- Gestion de produit et rédaction de user stories.
- Priorisation MoSCoW.
- Value Proposition Canvas.
- Prévisions de ventes et calcul du point mort.
- Analyse de risques.

#### Soft skills

- Vision stratégique.
- Arbitrage et priorisation.
- Capacité à concilier les besoins métier, utilisateurs et techniques.
- Communication.

#### Tâches du Gantt

- 3.1 — Ateliers d'idéation.
- 3.2 — Proposition de valeur et modèle économique.
- 5.1 — Cahier des charges fonctionnel et périmètre du MVP.
- 5.3 — Profils et compétences.
- 5.5 — Registre des risques.
- 5.10 — Revue qualité des livrables.

#### Collaborations

- **Analyste marché** : segments, prix et prévisions de ventes pour le modèle économique (3.2).
- **UX researcher et UX/UI designer** : choix des concepts en atelier d'idéation (3.1).
- **Architecte IoT** : faisabilité technique des fonctionnalités retenues dans le MVP (5.1).
- **Chef de projet** : risques et budget (5.5, 5.6), revue qualité (5.10).

#### Contribution à la réussite

Maintenir un produit utile et réalisable, en évitant la dispersion fonctionnelle.

---

### 3.3 Analyste marché

**Pôle :** Études et expérience utilisateur · **Effectif :** 1 · **Origine :** interne · **Intervention :** phases 2 et 3

#### Mission

Analyser l'environnement commercial du projet afin d'évaluer son potentiel, son positionnement et les opportunités de marché.

#### Responsabilités

- Estimer la taille du marché et identifier les segments prioritaires.
- Repérer les contraintes réglementaires applicables.
- Analyser les offres concurrentes et leur positionnement tarifaire.
- Croiser les résultats des analyses dans la synthèse de recherche.
- Fournir les hypothèses de prix et de volumes du modèle économique.

#### Compétences techniques

- Recherche documentaire et veille sectorielle.
- Estimation TAM / SAM / SOM et segmentation.
- Analyse PESTEL.
- Benchmark, cartographie de positionnement et SWOT.
- Analyse de données quantitatives.

#### Soft skills

- Esprit analytique et esprit critique.
- Rigueur dans la collecte des informations.
- Capacité de synthèse.
- Objectivité.

#### Tâches du Gantt

- 2.1 — Étude de marché.
- 2.2 — Analyse concurrentielle.
- 2.4 — Synthèse de recherche et opportunités.
- 3.2 — Proposition de valeur et modèle économique.

#### Collaborations

- **UX researcher** : transmission des segments prioritaires qui orientent la recherche utilisateur (2.1 → 2.3) ; rédaction commune de la synthèse (2.4).
- **Product manager** : hypothèses de prix et de volumes du modèle économique (3.2).

#### Contribution à la réussite

Vérifier que le projet répond à une opportunité de marché réelle.

---

### 3.4 UX researcher

**Pôle :** Études et expérience utilisateur · **Effectif :** 1 · **Origine :** interne · **Intervention :** phases 2, 3 et 7

#### Mission

Comprendre les usages, les attentes et les réticences des utilisateurs afin de vérifier la pertinence de la solution envisagée.

#### Responsabilités

- Définir le protocole de recherche utilisateur.
- Conduire les entretiens et diffuser le questionnaire, avec l'appui du panel externe.
- Analyser les retours qualitatifs et quantitatifs.
- Construire les personas et prioriser les fonctionnalités.
- Conduire les tests utilisateurs en bêta.

#### Compétences techniques

- Entretiens semi-directifs.
- Conception et analyse de questionnaires.
- Personas.
- Priorisation MoSCoW.
- Protocoles de tests utilisateurs.

#### Soft skills

- Écoute active.
- Neutralité et empathie.
- Capacité de synthèse.

#### Tâches du Gantt

- 2.3 — Recherche utilisateur.
- 2.4 — Synthèse de recherche et opportunités.
- 3.1 — Ateliers d'idéation.
- 7.6 — Tests utilisateurs en bêta.

#### Collaborations

- **Analyste marché** : segments prioritaires reçus (2.1) et synthèse commune (2.4).
- **UX/UI designer et product manager** : personas et besoins prioritaires apportés aux ateliers d'idéation (3.1).
- **Ingénieur QA** : passage des prototypes validés en tests système à la bêta (7.5 → 7.6).

#### Contribution à la réussite

Fonder les décisions sur les besoins réels des utilisateurs plutôt que sur des hypothèses internes.

---

### 3.5 UX/UI designer

**Pôle :** Études et expérience utilisateur · **Effectif :** 1 · **Origine :** interne · **Intervention :** phases 3 et 6

#### Mission

Traduire les besoins identifiés en parcours et en interfaces cohérents, compréhensibles et accessibles.

#### Responsabilités

- Animer les ateliers d'idéation.
- Concevoir les parcours utilisateurs, les wireframes et les maquettes.
- Construire un prototype interactif de l'application.
- Transmettre les maquettes aux développeurs mobiles.

#### Compétences techniques

- UX et UI design.
- Wireframing et prototypage interactif.
- Design systems.
- Outils de conception d'interface.

#### Soft skills

- Créativité.
- Sens de l'ergonomie.
- Capacité à itérer.
- Collaboration pluridisciplinaire.

#### Tâches du Gantt

- 3.1 — Ateliers d'idéation.
- 6.3 — Design UX/UI de l'application.

#### Collaborations

- **UX researcher et product manager** : sélection des concepts en atelier (3.1).
- **Développeurs mobiles** : remise des maquettes et du design system avant le développement (6.3 → 7.3).

#### Contribution à la réussite

Rendre le produit simple à utiliser et faciliter son adoption.

---

### 3.6 Architecte IoT

**Pôle :** Architecture et ingénierie · **Effectif :** 1 · **Origine :** interne · **Intervention :** phases 4 à 6

#### Mission

Définir l'architecture technique de la solution connectée et vérifier la faisabilité des échanges entre capteurs, électronique embarquée, services cloud et application.

#### Responsabilités

- Concevoir le banc d'essai et arbitrer le protocole HTTP ou MQTT.
- Rédiger le rapport de faisabilité.
- Apporter la vision technique au périmètre du MVP.
- Définir l'architecture système (matériel, firmware, cloud, application).
- Mettre en place les environnements de développement et l'infrastructure cloud.

#### Compétences techniques

- Architecture IoT et flux de données.
- Microcontrôleurs ESP32 et protocoles Wi-Fi.
- HTTP, MQTT et architecture d'API.
- Infrastructure cloud et intégration continue.
- Principes de cybersécurité IoT.

#### Soft skills

- Vision système.
- Capacité d'arbitrage technique.
- Anticipation des risques.
- Coordination technique.

#### Tâches du Gantt

- 4.1 — Étude technique et preuve de concept (banc d'essai).
- 4.5 — Rapport de faisabilité.
- 5.1 — Cahier des charges fonctionnel et périmètre du MVP.
- 6.2 — Architecture système.
- 6.6 — Mise en place des environnements de développement et de l'infrastructure cloud.

#### Collaborations

- **Ingénieurs électroniques** : réalisation du banc d'essai (4.1) puis conception électronique à partir de l'architecture (6.2 → 6.4).
- **Expert cybersécurité, acheteur et ingénieur industrialisation** : consolidation des quatre volets de faisabilité dans le rapport (4.5).
- **Développeurs** : remise de l'architecture et des environnements avant le développement (6.2, 6.6 → 7.1 à 7.3).

#### Contribution à la réussite

Garantir la cohérence technique de la solution et limiter les risques d'intégration.

---

### 3.7 Ingénieur électronique

**Pôle :** Architecture et ingénierie · **Effectif :** 2 · **Origine :** interne · **Intervention :** phases 4, 6 et 7

#### Mission

Concevoir et valider l'électronique de la solution, du banc d'essai jusqu'aux prototypes physiques.

#### Responsabilités

- Câbler le banc d'essai et contrôler la lecture de la température.
- Choisir les composants et vérifier leurs caractéristiques électriques.
- Concevoir les schémas et l'intégration mécanique dans le réfrigérateur.
- Assembler et valider les prototypes physiques.

#### Compétences techniques

- Électronique numérique et capteurs.
- Microcontrôleurs ESP32.
- Schémas électroniques et conception de cartes.
- Prototypage, mesures et tests électriques.

#### Soft skills

- Rigueur technique.
- Respect des règles de sécurité.
- Esprit expérimental.
- Capacité de diagnostic.

#### Tâches du Gantt

- 4.1 — Étude technique et preuve de concept (banc d'essai).
- 6.4 — Conception électronique et intégration mécanique.
- 7.4 — Prototypes physiques.

#### Collaborations

- **Architecte IoT** : validation de la chaîne du banc d'essai (4.1) et respect de l'architecture (6.4).
- **Acheteur** : nomenclature des composants à commander (6.4 → 6.7).
- **Développeurs embarqués** : mise au point du firmware sur les cartes (7.1, 7.4).
- **Ingénieurs industrialisation** : transmission des prototypes pour adapter la ligne de production (7.4 → 8.2).

#### Contribution à la réussite

Réduire les risques liés au choix et à l'intégration des composants électroniques.

---

### 3.8 Acheteur

**Pôle :** Architecture et ingénierie · **Effectif :** 1 · **Origine :** interne · **Intervention :** phases 4, 6 et 8

#### Mission

Identifier les fournisseurs, sécuriser les approvisionnements en composants et maîtriser leurs coûts et leurs délais.

#### Responsabilités

- Consulter les fournisseurs déjà référencés par l'entreprise.
- Comparer les offres, les coûts et les délais.
- Commander les composants des prototypes.
- Commander les composants de présérie et de série initiale.
- Suivre les livraisons et alerter en cas de retard.

#### Compétences techniques

- Sourcing et consultation de fournisseurs.
- Négociation.
- Analyse des coûts.
- Gestion des délais d'approvisionnement.

#### Soft skills

- Rigueur et organisation.
- Anticipation.
- Sens de la négociation.

#### Tâches du Gantt

- 4.2 — Consultation des fournisseurs de composants.
- 6.7 — Commande et réception des composants des prototypes.
- 8.3 — Commande et réception des composants de présérie et de série initiale.

#### Collaborations

- **Architecte IoT** : coûts et disponibilité des composants pour le rapport de faisabilité (4.2 → 4.5).
- **Ingénieurs électroniques** : nomenclature des prototypes (6.4 → 6.7).
- **Ingénieurs industrialisation** : volumes de présérie et de série initiale (8.3 → 8.4, 9.3).

#### Contribution à la réussite

Éviter qu'un retard de livraison bloque les prototypes ou la production.

---

### 3.9 Ingénieur industrialisation

**Pôle :** Architecture et ingénierie · **Effectif :** 3 · **Origine :** interne · **Intervention :** phases 4, 8 et 9

#### Mission

Préparer l'intégration industrielle des modules connectés sur la plateforme frigorifique existante, puis la production.

#### Responsabilités

- Auditer la capacité des lignes de production et du service après-vente.
- Adapter la ligne de production et l'outillage.
- Conduire la présérie.
- Lancer la production de la série initiale et organiser la logistique.

#### Compétences techniques

- Méthodes et process industriels.
- Analyse de capacité.
- Conception d'outillage et de postes de test.
- Préparation de présérie.
- Organisation du service après-vente.

#### Soft skills

- Vision industrielle.
- Anticipation.
- Résolution de problèmes.

#### Tâches du Gantt

- 4.3 — Audit de la capacité industrielle et du support après-vente.
- 8.2 — Adaptation de la ligne de production et outillage.
- 8.4 — Présérie.
- 9.3 — Production série initiale et logistique.

#### Collaborations

- **Architecte IoT** : contraintes de production pour le rapport de faisabilité (4.3 → 4.5).
- **Ingénieurs électroniques** : prototypes servant de référence à l'outillage (7.4 → 8.2).
- **Acheteur** : réception des composants de présérie (8.3 → 8.4).
- **Responsable support** : retours de la présérie utilisés pour former le service après-vente (8.4 → 9.2).

#### Contribution à la réussite

Vérifier que le produit peut être fabriqué dans des conditions industrielles réalistes.

---

### 3.10 Expert cybersécurité

**Pôle :** Architecture et ingénierie · **Effectif :** 1 · **Origine :** interne · **Intervention :** phase 4

#### Mission

Évaluer les risques de cybersécurité de la solution connectée et définir les exigences de protection des équipements, des communications et des données.

#### Responsabilités

- Identifier les surfaces d'attaque et les risques liés aux communications.
- Définir les exigences d'authentification, de chiffrement et de contrôle d'accès.
- Conduire l'analyse de conformité RGPD.
- Formuler des recommandations pour l'architecture système.

#### Compétences techniques

- Cybersécurité IoT et sécurité réseau.
- Sécurisation des API.
- Chiffrement et gestion des accès.
- Analyse de risques.
- RGPD.

#### Soft skills

- Esprit critique.
- Rigueur.
- Pédagogie auprès des équipes techniques.

#### Tâches du Gantt

- 4.4 — Analyse sécurité et conformité RGPD.

#### Collaborations

- **Architecte IoT** : exigences de sécurité intégrées au rapport de faisabilité (4.4 → 4.5) puis à l'architecture système (6.2).

#### Contribution à la réussite

Intégrer la sécurité et la protection des données dès la conception.

---

### 3.11 Ingénieur conformité

**Pôle :** Architecture et ingénierie · **Effectif :** 1 · **Origine :** interne · **Intervention :** phase 8

#### Mission

Obtenir les certifications réglementaires nécessaires à la mise sur le marché.

#### Responsabilités

- Identifier les normes et essais applicables.
- Constituer le dossier technique.
- Coordonner les essais avec le laboratoire externe.
- Suivre les écarts et les actions correctives.

#### Compétences techniques

- Marquage CE.
- Sécurité électrique et compatibilité électromagnétique.
- Réglementation des équipements radio.
- Gestion documentaire réglementaire.

#### Soft skills

- Rigueur documentaire.
- Organisation.
- Coordination avec les organismes externes.

#### Tâches du Gantt

- 8.1 — Certifications (CE, équipements radio, sécurité électrique).

#### Collaborations

- **Ingénieurs QA** : prototypes validés en tests système, envoyés au laboratoire (7.5 → 8.1).
- **Laboratoire de certification externe** : planification et suivi des essais.

#### Contribution à la réussite

Démontrer la conformité du produit avant sa commercialisation.

---

### 3.12 Développeur embarqué

**Pôle :** Développement et qualité · **Effectif :** 2 · **Origine :** recrutement (6.1) · **Intervention :** phase 7

#### Mission

Développer le firmware qui collecte, traite et transmet les données des capteurs.

#### Responsabilités

- Développer le firmware et la lecture des capteurs.
- Gérer les communications réseau et les pertes de connexion.
- Participer aux tests d'intégration.

#### Compétences techniques

- C et C++ embarqués.
- ESP32 et Wi-Fi.
- HTTP ou MQTT.
- Gestion de la mémoire et des ressources.
- Débogage matériel et logiciel.

#### Soft skills

- Rigueur.
- Capacité de diagnostic.
- Travail en équipe.

#### Tâches du Gantt

- 7.1 — Firmware embarqué.

#### Collaborations

- **Ingénieurs électroniques** : mise au point du firmware sur les prototypes (7.4).
- **Développeurs backend** : format des données échangées avec le cloud (7.2).
- **Ingénieurs QA** : correction des anomalies relevées en tests système (7.5).

#### Contribution à la réussite

Assurer une collecte et une transmission fiables des données.

---

### 3.13 Développeur backend

**Pôle :** Développement et qualité · **Effectif :** 2 · **Origine :** recrutement (6.1) · **Intervention :** phase 7

#### Mission

Développer les services cloud qui reçoivent, stockent et mettent à disposition les données des réfrigérateurs.

#### Responsabilités

- Développer les API et la gestion des utilisateurs.
- Concevoir le stockage des données.
- Mettre en œuvre les exigences de sécurité définies en phase 4.
- Participer aux tests d'intégration.

#### Compétences techniques

- Développement backend et API REST.
- Bases de données.
- Authentification et sécurité applicative.
- Tests automatisés.

#### Soft skills

- Esprit d'analyse.
- Rigueur.
- Collaboration technique.

#### Tâches du Gantt

- 7.2 — Backend cloud et API.

#### Collaborations

- **Développeurs embarqués et mobiles** : contrats d'API partagés (7.1, 7.3).
- **Ingénieurs QA** : correction des anomalies relevées en tests système (7.5).

#### Contribution à la réussite

Garantir la disponibilité, la cohérence et la sécurité des données.

---

### 3.14 Développeur mobile

**Pôle :** Développement et qualité · **Effectif :** 2 · **Origine :** recrutement (6.1) · **Intervention :** phase 7

#### Mission

Développer l'application qui permet aux utilisateurs de consulter l'inventaire, les dates limites de consommation et les alertes.

#### Responsabilités

- Intégrer les maquettes UX/UI.
- Connecter l'application aux API.
- Implémenter les fonctionnalités du MVP.
- Participer aux tests fonctionnels.

#### Compétences techniques

- Développement mobile iOS et Android.
- Intégration d'API.
- Gestion des états applicatifs.
- Accessibilité.
- Tests applicatifs.

#### Soft skills

- Sens du détail.
- Orientation utilisateur.
- Rigueur.

#### Tâches du Gantt

- 7.3 — Application mobile.

#### Collaborations

- **UX/UI designer** : maquettes et design system (6.3).
- **Développeurs backend** : contrats d'API (7.2).
- **Ingénieurs QA** : correction des anomalies relevées en tests système (7.5).

#### Contribution à la réussite

Donner aux utilisateurs un accès simple aux fonctionnalités du produit.

---

### 3.15 Ingénieur QA

**Pôle :** Développement et qualité · **Effectif :** 3 · **Origine :** recrutement (6.1) · **Intervention :** phase 7

#### Mission

Vérifier que le produit intégré répond aux exigences du cahier des charges avant la bêta et la certification.

#### Responsabilités

- Définir la stratégie et les scénarios de test.
- Réaliser les tests d'intégration et les tests système.
- Documenter les anomalies et suivre leur correction.
- Vérifier les critères d'acceptation du MVP.

#### Compétences techniques

- Tests fonctionnels, d'intégration et d'API.
- Automatisation des tests.
- Outils de suivi des anomalies.

#### Soft skills

- Rigueur et méthode.
- Esprit critique.
- Communication claire.

#### Tâches du Gantt

- 7.5 — Intégration et tests système.

#### Collaborations

- **Développeurs** : remontée et suivi des anomalies (7.1 à 7.3).
- **UX researcher** : prototypes validés transmis pour la bêta (7.5 → 7.6).
- **Ingénieur conformité** : prototypes validés transmis au laboratoire (7.5 → 8.1).

#### Contribution à la réussite

Réduire les défauts et fiabiliser le produit avant sa mise entre les mains des utilisateurs.

---

### 3.16 Responsable marketing

**Pôle :** Déploiement commercial et accompagnement · **Effectif :** 1 · **Origine :** interne · **Intervention :** phase 9

#### Mission

Définir la stratégie de mise sur le marché et le positionnement commercial du produit.

#### Responsabilités

- Définir le positionnement, le prix et les canaux de distribution.
- Préparer les messages et les actions de communication.
- Construire le plan de lancement.

#### Compétences techniques

- Marketing produit et stratégique.
- Stratégie tarifaire.
- Marketing digital.
- Distribution et canaux commerciaux.

#### Soft skills

- Vision commerciale.
- Créativité.
- Orientation client.

#### Tâches du Gantt

- 9.1 — Stratégie de lancement (prix, canaux, marketing).

#### Collaborations

- **UX researcher** : enseignements de la bêta (7.6 → 9.1).
- **Responsable support** : cohérence entre les promesses commerciales et le service après-vente (9.1, 9.2).

#### Contribution à la réussite

Aligner la proposition de valeur et le marché ciblé au moment du lancement.

---

### 3.17 Responsable support

**Pôle :** Déploiement commercial et accompagnement · **Effectif :** 1 · **Origine :** interne · **Intervention :** phase 9

#### Mission

Préparer l'assistance aux utilisateurs et le service après-vente avant la mise sur le marché.

#### Responsabilités

- Définir les niveaux de prise en charge et les procédures d'escalade.
- Rédiger la documentation et les supports de formation.
- Former les équipes du service après-vente.
- Préparer l'outil de suivi des incidents.

#### Compétences techniques

- Support client et gestion des incidents.
- Documentation utilisateur.
- Procédures de diagnostic.
- Outils de ticketing.
- Formation.

#### Soft skills

- Écoute et patience.
- Pédagogie.
- Gestion des situations difficiles.

#### Tâches du Gantt

- 9.2 — Formation du service après-vente et du support.

#### Collaborations

- **Ingénieurs industrialisation** : défauts relevés en présérie, intégrés aux procédures de diagnostic (8.4 → 9.2).
- **Responsable marketing** : cohérence entre l'offre commerciale et le support (9.1).

#### Contribution à la réussite

Assurer un accompagnement fiable des utilisateurs dès la commercialisation.

---

## 4. Mobilisation par phase

| Phase | Profils mobilisés | Effectif maximal | Statut |
|---|---|---|---|
| 1. Lancement et cadrage | Chef de projet | 1 | Prévue |
| 2. Recherche | Analyste marché, UX researcher | 2 | Prévue |
| 3. Idéation et modèle économique | UX/UI designer, Product manager, UX researcher, Analyste marché | 3 | Prévue |
| 4. Étude de faisabilité | Architecte IoT, Ingénieur électronique, Acheteur, Ingénieur industrialisation, Expert cybersécurité | 5 | Prévue |
| 5. PMP et décision | Product manager, Architecte IoT, Chef de projet | 2 | Prévue |
| 6. Conception détaillée | Chef de projet, Architecte IoT, UX/UI designer, Ingénieurs électroniques, Acheteur | 5 | Conditionnelle |
| 7. Développement | Développeurs embarqués, backend et mobiles, Ingénieurs électroniques, Ingénieurs QA, UX researcher | 8 | Conditionnelle |
| 8. Certification et industrialisation | Ingénieur conformité, Ingénieurs industrialisation, Acheteur | 4 | Conditionnelle |
| 9. Préparation de la commercialisation | Responsable marketing, Responsable support, Ingénieurs industrialisation | 4 | Conditionnelle |
| 10. Pilotage | Chef de projet | 1 | Transversale |

L'effectif maximal correspond au nombre de personnes présentes en même temps sur la phase, d'après les ETP du Gantt.

---

## 5. Hypothèses et limites

1. Les profils décrivent des fonctions et non des personnes nommées.
2. Seuls les développeurs et les ingénieurs QA sont recrutés ; les autres profils sont des salariés de l'entreprise (HP-10).
3. Un effectif supérieur à 1 correspond à plusieurs personnes du même profil travaillant ensemble (HP-15).
4. Le choix définitif des composants et du protocole HTTP ou MQTT dépend de l'étude de faisabilité.
5. La mobilisation des profils des phases 6 à 9 dépend d'une décision go favorable.

---

## 6. Références

- [Document de cadrage](../01-cadrage/document-de-cadrage.md)
- [Plan de recherche](../01-cadrage/plan-de-recherche.md)
- [Feuille de route](../01-cadrage/feuille-de-route.md)
- [Gantt](gantt.xlsx)
- [Liste des ressources](liste-des-ressources.md)
- [Registre des risques](registre-des-risques.md)