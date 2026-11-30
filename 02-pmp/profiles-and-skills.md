# SMART FRIDGE — Profils et compétences du projet

**Document :** `02-pmp/profiles-and-skills.md`  
**Projet :** Smart Fridge  
**Version :** 1.0  
**Date :** 30 novembre 2026  
**Statut :** Document de référence PMP  
**Périmètre :** Profils opérationnels, compétences et responsabilités

---

## 1. Objet du document

Ce document définit les profils professionnels nécessaires à la conduite du projet Smart Fridge.

Il permet de :

- Identifier les compétences nécessaires à chaque phase du projet.
- Définir les responsabilités et les contributions de chaque profil.
- Clarifier les interfaces entre les différents métiers.
- Associer les profils aux tâches et livrables du Gantt.
- Anticiper les besoins humains et techniques en cas de décision favorable de poursuite du projet.

Les profils décrits correspondent à des **fonctions professionnelles**. Ils ne constituent pas une affectation nominative des membres de l'équipe.

## 2. Organisation générale de l'équipe

L'organisation repose sur une équipe projet unique, mobilisant des compétences complémentaires en pilotage, études, conception, développement, industrialisation et commercialisation.

Les 17 profils opérationnels sont répartis en cinq pôles.

| Pôle | Profils |
|---|---|
| Pilotage et produit | Chef de projet, Product Manager |
| Études et expérience utilisateur | Analyste marché, UX Researcher, UX/UI Designer |
| Architecture et ingénierie | Architecte IoT, Ingénieur électronique, Ingénieur industrialisation, Acheteur, Expert cybersécurité, Ingénieur conformité |
| Développement et qualité | Développeur embarqué, Développeur Backend, Développeur Mobile, Ingénieur QA |
| Déploiement commercial et accompagnement | Responsable marketing, Responsable support |

### Gouvernance

Le Sponsor et le Comité de direction interviennent dans la gouvernance du projet. Ils ne sont pas comptabilisés parmi les 17 profils opérationnels.

Le Sponsor intervient notamment dans les validations intermédiaires et les décisions de passage de phase. Le Comité de direction intervient dans la décision finale Go/No-Go.

## 3. Principes de mobilisation

La mobilisation des profils dépend de l'avancement et des décisions du projet.

### Phase actuelle : cadrage, études et faisabilité

Les compétences sont mobilisées pour :
- Étudier le marché et les besoins utilisateurs.
- Définir la proposition de valeur.
- Évaluer la faisabilité technique, industrielle, économique et réglementaire.
- Construire le périmètre fonctionnel du MVP.
- Préparer le dossier de décision.

### Banc de test indépendant

Le projet prévoit un banc de test indépendant permettant de valider certains principes techniques sans intervenir sur un réfrigérateur réel.

Le périmètre de test envisagé comprend :
- Une carte ESP32 DevKit.
- Une sonde de température DS18B20.
- Une résistance de 4,7 kΩ.
- Une breadboard et des fils de connexion.
- Une alimentation USB basse tension.
- Éventuellement une LED, un buzzer ou un écran OLED.

Le principe fonctionnel étudié est :

**Capteur → ESP32 → Wi-Fi → Application → Visualisation et alerte**

Le choix entre HTTP et MQTT reste à étudier.

Le banc de test ne comprend pas de raccordement au secteur 230 V, au compresseur ou au circuit frigorifique d'un appareil réel.

### Phases conditionnelles après Go/No-Go

Les phases de conception détaillée, développement, certification, industrialisation et préparation commerciale sont conditionnées à une décision favorable.

Les compétences associées sont décrites dans ce document pour anticiper les ressources nécessaires, sans considérer leur mobilisation comme déjà autorisée.

---

# 4. Fiches des profils professionnels

## 4.1 Chef de projet

**Pôle :** Pilotage et coordination  
**Intervention :** Transversale, sur l'ensemble du projet.

### Mission

Piloter le projet dans ses dimensions organisationnelles, humaines, temporelles et financières. Garantir la cohérence entre les objectifs, les ressources, les livrables et les décisions de gouvernance.

### Responsabilités principales

- Définir et maintenir le cadre de pilotage du projet.
- Organiser les réunions et coordonner les contributeurs.
- Construire et mettre à jour le planning.
- Suivre les charges, les ressources et les budgets.
- Identifier les risques, dépendances et points de blocage.
- Suivre la production des livrables.
- Préparer les points de décision.
- Assurer la communication interne et exécutive.
- Maintenir le PMP à jour.

### Compétences techniques

- Maîtrise des outils de gestion de projet.
- Construction et suivi de diagrammes de Gantt.
- Gestion des charges et des ressources.
- Suivi budgétaire.
- Gestion documentaire.
- Maîtrise des outils collaboratifs et de reporting.

### Compétences méthodologiques et comportementales

- Planification et organisation.
- Gestion des risques.
- Animation d'équipe.
- Communication structurée.
- Capacité de synthèse.
- Gestion des priorités.
- Prise de décision et résolution de problèmes.

### Tâches Gantt et livrables

- 1.1 — Kick-off et charte projet.
- 1.2 — Cadrage du projet.
- 1.3 — Plan de recherche.
- 1.4 — Roadmap.
- 5.2 — Mise à jour du Gantt.
- 5.3 — Profils et compétences.
- 5.4 — Liste des ressources.
- 5.5 — Registre des risques.
- 5.6 — Proposition budgétaire.
- 5.7 — PMP.
- 5.8 — Communication interne.
- 5.9 — Communication exécutive.
- 10.1 — Suivi et pilotage du projet.

### Interfaces

Tous les profils opérationnels, Sponsor et Comité de direction.

### Contribution à la réussite

Assurer la maîtrise du projet, la coordination des métiers et la disponibilité d'informations fiables pour les décisions de gouvernance.

---

## 4.2 Analyste marché

**Pôle :** Études et stratégie  
**Intervention :** Cadrage et étude de marché.

### Mission

Analyser l'environnement commercial du projet afin d'évaluer son potentiel, son positionnement et les opportunités de marché.

### Responsabilités principales

- Étudier le marché du réfrigérateur connecté.
- Identifier les segments de clientèle.
- Évaluer les tendances et facteurs d'évolution.
- Analyser les solutions concurrentes.
- Étudier les offres et positionnements tarifaires.
- Identifier les opportunités et menaces.
- Contribuer à l'évaluation du potentiel commercial.

### Compétences techniques

- Études de marché.
- Analyse concurrentielle.
- Analyse PESTEL.
- SWOT.
- Analyse des cinq forces de Porter.
- TAM, SAM et SOM.
- Analyse de données quantitatives.
- Recherche documentaire et veille sectorielle.

### Compétences méthodologiques et comportementales

- Esprit analytique.
- Rigueur dans la collecte des informations.
- Capacité de synthèse.
- Objectivité.
- Esprit critique.

### Tâches Gantt et livrables

- 2.1 — Étude de marché.
- 2.2 — Analyse concurrentielle.

### Interfaces

Chef de projet, Product Manager, UX Researcher et Responsable marketing.

### Contribution à la réussite

Fournir une compréhension structurée du marché et permettre de vérifier que le projet répond à une opportunité réelle.

---

## 4.3 UX Researcher

**Pôle :** Expérience utilisateur  
**Intervention :** Recherche utilisateur et validation des besoins.

### Mission

Comprendre les usages, attentes, difficultés et motivations des utilisateurs afin de vérifier la pertinence de la solution envisagée.

### Responsabilités principales

- Définir les protocoles de recherche utilisateur.
- Préparer et conduire les entretiens.
- Organiser les observations d'usage.
- Construire et diffuser les questionnaires.
- Analyser les retours qualitatifs et quantitatifs.
- Identifier les besoins récurrents.
- Construire les personas.
- Cartographier les parcours utilisateurs.
- Contribuer à la priorisation des besoins.

### Compétences techniques

- Entretiens utilisateurs.
- Questionnaires.
- Observation terrain.
- Analyse qualitative et quantitative.
- Personas.
- User Journey Mapping.
- Jobs To Be Done.
- Méthodes de recherche UX.

### Compétences méthodologiques et comportementales

- Écoute active.
- Neutralité.
- Empathie.
- Esprit de synthèse.
- Capacité à formuler des hypothèses vérifiables.

### Tâches Gantt et livrables

- 2.3 — Recherche utilisateur.
- 2.4 — Synthèse des recherches.
- 7.6 — Tests utilisateurs bêta, sous réserve de Go/No-Go.

### Interfaces

Analyste marché, UX/UI Designer, Product Manager et Chef de projet.

### Contribution à la réussite

Éviter de concevoir une solution uniquement à partir d'hypothèses internes et replacer les besoins réels des utilisateurs au centre des décisions.

---

## 4.4 UX/UI Designer

**Pôle :** Conception produit  
**Intervention :** Idéation, conception et expérience utilisateur.

### Mission

Concevoir une expérience utilisateur cohérente, compréhensible et accessible, en traduisant les besoins identifiés en interfaces et parcours fonctionnels.

### Responsabilités principales

- Participer aux ateliers d'idéation.
- Concevoir les parcours utilisateurs.
- Réaliser les wireframes.
- Produire les maquettes d'interface.
- Définir les principes de navigation.
- Construire un prototype fonctionnel ou interactif.
- Collaborer avec les équipes de développement.
- Intégrer les retours des tests utilisateurs.

### Compétences techniques

- UX Design.
- UI Design.
- Wireframing.
- Prototypage.
- Design systems.
- Architecture de l'information.
- Outils de conception d'interface.

### Compétences méthodologiques et comportementales

- Créativité.
- Sens de l'ergonomie.
- Écoute utilisateur.
- Capacité à itérer.
- Collaboration pluridisciplinaire.

### Tâches Gantt et livrables

- 3.1 — Idéation et design sprint.
- 6.3 — UX/UI de l'application, sous réserve de Go/No-Go.

### Interfaces

UX Researcher, Product Manager, Architecte IoT, Développeur Mobile et Chef de projet.

### Contribution à la réussite

Transformer les besoins utilisateurs en une expérience concrète et faciliter l'adoption de la solution.

---

## 4.5 Product Manager

**Pôle :** Stratégie produit  
**Intervention :** Définition de la valeur et du périmètre fonctionnel.

### Mission

Garantir la cohérence entre les besoins utilisateurs, la proposition de valeur, les objectifs business et les fonctionnalités du produit.

### Responsabilités principales

- Définir la vision produit.
- Formaliser la proposition de valeur.
- Construire le modèle économique avec les parties prenantes.
- Prioriser les fonctionnalités.
- Définir le périmètre du MVP.
- Formaliser les exigences fonctionnelles.
- Arbitrer les besoins selon leur valeur.
- Maintenir la cohérence entre les études et la conception.

### Compétences techniques

- Product Management.
- Product Discovery.
- Product Roadmap.
- User Stories.
- Backlog Management.
- MoSCoW.
- Kano.
- Value Proposition Canvas.
- Business Model Canvas.

### Compétences méthodologiques et comportementales

- Vision stratégique.
- Arbitrage.
- Priorisation.
- Communication.
- Capacité à concilier les besoins métier, utilisateurs et techniques.

### Tâches Gantt et livrables

- 3.2 — Proposition de valeur et modèle économique.
- 5.1 — Spécifications fonctionnelles et périmètre MVP.

### Interfaces

Chef de projet, Analyste marché, UX Researcher, UX/UI Designer et Architecte IoT.

### Contribution à la réussite

Maintenir un produit cohérent, utile et réalisable, en évitant la dispersion fonctionnelle.

---

## 4.6 Architecte IoT

**Pôle :** Architecture et ingénierie  
**Intervention :** Faisabilité technique et architecture de la solution.

### Mission

Définir l'architecture technique globale de la solution connectée et vérifier la faisabilité des échanges entre les capteurs, les équipements embarqués, les services backend et les applications.

### Responsabilités principales

- Étudier l'architecture IoT envisagée.
- Identifier les composants matériels et logiciels.
- Définir les flux de données.
- Étudier les protocoles de communication.
- Évaluer les contraintes de connectivité.
- Définir les principes d'intégration entre les composants.
- Contribuer au choix des technologies.
- Coordonner les études techniques.
- Produire l'analyse de faisabilité technique.

### Banc de test indépendant

L'Architecte IoT pilote la conception fonctionnelle du banc de test indépendant.

Il définit notamment :

- L'architecture du banc.
- Le rôle de l'ESP32 DevKit.
- L'intégration de la sonde DS18B20.
- La transmission des données par Wi-Fi.
- Le principe de communication HTTP ou MQTT, qui reste à arbitrer.
- Les échanges entre le matériel et une application de visualisation.
- Les critères permettant de vérifier la chaîne de transmission.

Le banc sert à démontrer la faisabilité du principe technique. Il ne constitue pas un prototype industriel intégré à un réfrigérateur réel.

### Compétences techniques

- Architecture IoT.
- Microcontrôleurs.
- ESP32.
- Protocoles Wi-Fi.
- HTTP et MQTT.
- Architecture API.
- Flux de données.
- Intégration hardware/software.
- Principes de cybersécurité IoT.

### Compétences méthodologiques et comportementales

- Vision système.
- Analyse des contraintes.
- Capacité d'arbitrage technique.
- Documentation.
- Coordination technique.
- Anticipation des risques.

### Tâches Gantt et livrables

- 4.1 — Étude technique et preuve de concept.
- 4.5 — Rapport de faisabilité.
- 6.2 — Architecture système matérielle, firmware, cloud et application, sous réserve de Go/No-Go.

### Interfaces

Ingénieur électronique, Expert cybersécurité, Développeur embarqué, Développeur Backend, Développeur Mobile, Ingénieur QA et Chef de projet.

### Contribution à la réussite

Garantir la cohérence technique de la solution et limiter les risques d'intégration entre les différents composants.

---

## 4.7 Acheteur

**Pôle :** Achats et approvisionnement  
**Intervention :** Consultation fournisseurs et estimation des approvisionnements.

### Mission

Identifier les composants, équipements et fournisseurs nécessaires au projet, puis évaluer les conditions d'approvisionnement.

### Responsabilités principales

- Identifier les besoins matériels.
- Rechercher des fournisseurs.
- Comparer les offres.
- Évaluer les coûts et délais.
- Vérifier les disponibilités.
- Identifier les risques d'approvisionnement.
- Préparer les consultations fournisseurs.
- Contribuer aux estimations budgétaires.

### Compétences techniques

- Sourcing.
- Consultation fournisseurs.
- Analyse comparative.
- Négociation.
- Gestion des achats.
- Analyse des coûts.
- Gestion des délais d'approvisionnement.

### Compétences méthodologiques et comportementales

- Rigueur.
- Organisation.
- Négociation.
- Anticipation.
- Capacité d'analyse.

### Tâches Gantt et livrables

- 4.2 — Consultation fournisseurs.

### Interfaces

Chef de projet, Architecte IoT, Ingénieur électronique et Ingénieur industrialisation.

### Contribution à la réussite

Sécuriser les approvisionnements et maîtriser les coûts et délais associés aux composants nécessaires.

---

## 4.8 Ingénieur industrialisation

**Pôle :** Ingénierie industrielle  
**Intervention :** Étude de la capacité industrielle et préparation de la production.

### Mission

Évaluer les conditions nécessaires à l'intégration industrielle de la solution et anticiper les adaptations nécessaires aux moyens de production.

### Responsabilités principales

- Étudier les capacités industrielles existantes.
- Identifier les contraintes d'intégration.
- Évaluer les adaptations potentielles des lignes.
- Analyser les besoins en outillage.
- Étudier les contraintes de production.
- Contribuer à l'estimation des coûts industriels.
- Préparer les hypothèses de pré-série.
- Évaluer les conditions de passage à l'industrialisation.

### Compétences techniques

- Industrialisation.
- Process de fabrication.
- Analyse de capacité.
- Méthodes industrielles.
- Outillage.
- Gestion des flux.
- Analyse des coûts de production.
- Préparation de pré-série.

### Compétences méthodologiques et comportementales

- Rigueur.
- Vision industrielle.
- Anticipation.
- Résolution de problèmes.
- Coordination avec les équipes techniques.

### Tâches Gantt et livrables

- 4.3 — Audit de capacité industrielle.
- 8.2 — Adaptation des lignes et outillages, sous réserve de Go/No-Go.
- 8.3 — Pré-série, sous réserve de Go/No-Go.
- 9.3 — Production initiale et logistique, sous réserve de Go/No-Go.

### Interfaces

Architecte IoT, Ingénieur électronique, Acheteur, Ingénieur conformité et Chef de projet.

### Contribution à la réussite

Vérifier que la solution pourra être produite dans des conditions industrielles réalistes.

---

## 4.9 Expert cybersécurité

**Pôle :** Sécurité des systèmes  
**Intervention :** Étude des risques numériques et protection des données.

### Mission

Évaluer les risques de cybersécurité associés à la solution connectée et définir les exigences de protection des équipements, des communications et des données.

### Responsabilités principales

- Identifier les risques de sécurité.
- Étudier les surfaces d'attaque.
- Évaluer les risques liés aux communications.
- Étudier l'authentification et le contrôle d'accès.
- Examiner la protection des données.
- Identifier les exigences de sécurité applicables.
- Formuler des recommandations techniques.
- Contribuer à l'analyse RGPD lorsque des données personnelles sont concernées.

### Compétences techniques

- Cybersécurité IoT.
- Sécurité réseau.
- Sécurisation des API.
- Authentification.
- Gestion des accès.
- Chiffrement.
- Analyse de risques.
- Protection des données.
- Principes RGPD.

### Compétences méthodologiques et comportementales

- Esprit critique.
- Rigueur.
- Confidentialité.
- Capacité à documenter les risques.
- Pédagogie auprès des équipes techniques.

### Tâches Gantt et livrables

- 4.4 — Étude cybersécurité et RGPD.

### Interfaces

Architecte IoT, Développeur Backend, Développeur Mobile, Développeur embarqué et Chef de projet.

### Contribution à la réussite

Réduire les risques de vulnérabilité et intégrer la sécurité dès la conception du produit.

---

## 4.10 Ingénieur électronique

**Pôle :** Ingénierie matérielle  
**Intervention :** Étude électronique et banc de test.

### Mission

Étudier les composants électroniques nécessaires à la solution et vérifier leur compatibilité avec les exigences fonctionnelles et techniques.

### Responsabilités principales

- Identifier les composants électroniques.
- Étudier les capteurs et interfaces.
- Vérifier les caractéristiques électriques.
- Évaluer les contraintes d'alimentation.
- Participer au choix des composants.
- Préparer les schémas et principes de câblage.
- Étudier les contraintes d'intégration physique.
- Contribuer à la validation matérielle.

### Banc de test indépendant

L'Ingénieur électronique assure la mise en œuvre matérielle du banc de test.

Le périmètre comprend notamment :

- ESP32 DevKit.
- Sonde DS18B20.
- Résistance de 4,7 kΩ.
- Breadboard.
- Fils de connexion.
- Alimentation USB basse tension.
- LED ou buzzer en option.
- Écran OLED en option.

Il réalise le câblage, vérifie les connexions et contrôle la lecture de la température.

Il participe à la validation de la chaîne matérielle avec l'Architecte IoT.

Aucune intervention sur un circuit frigorifique, un compresseur ou une alimentation secteur 230 V n'est prévue dans ce banc.

### Compétences techniques

- Électronique.
- Capteurs.
- Microcontrôleurs.
- ESP32.
- Lecture de capteurs numériques.
- Alimentation basse tension.
- Schémas électroniques.
- Prototypage sur breadboard.
- Mesures et tests électriques.

### Compétences méthodologiques et comportementales

- Rigueur technique.
- Respect des règles de sécurité.
- Précision.
- Esprit expérimental.
- Capacité à diagnostiquer les défauts.

### Tâches Gantt et livrables

- Contribution technique à 4.1 — Étude technique et preuve de concept.
- 6.4 — Intégration électronique et mécanique, sous réserve de Go/No-Go.

### Interfaces

Architecte IoT, Acheteur, Ingénieur industrialisation, Développeur embarqué et Ingénieur QA.

### Contribution à la réussite

Valider la faisabilité matérielle et réduire les risques liés au choix et à l'intégration des composants électroniques.

---

## 4.11 Ingénieur conformité

**Pôle :** Qualité réglementaire  
**Intervention :** Certification et conformité produit.

### Mission

Identifier et vérifier les exigences réglementaires et normatives applicables au produit avant sa mise sur le marché.

### Responsabilités principales

- Identifier les exigences réglementaires.
- Étudier les normes applicables.
- Préparer les démarches de conformité.
- Identifier les essais nécessaires.
- Coordonner les échanges avec les laboratoires.
- Suivre les résultats de certification.
- Identifier les écarts et actions correctives.
- Contribuer à la constitution du dossier technique.

### Compétences techniques

- Réglementation produit.
- Marquage CE.
- Sécurité électrique.
- Compatibilité électromagnétique.
- Réglementation radio.
- Normes applicables aux équipements électroniques.
- Gestion documentaire réglementaire.

### Compétences méthodologiques et comportementales

- Rigueur documentaire.
- Veille réglementaire.
- Organisation.
- Capacité à interpréter des exigences normatives.
- Coordination avec les organismes externes.

### Tâches Gantt et livrables

- 8.1 — Certifications CE, radio et sécurité électrique, sous réserve de Go/No-Go.

### Interfaces

Architecte IoT, Ingénieur électronique, Expert cybersécurité, Ingénieur industrialisation et Chef de projet.

### Contribution à la réussite

Permettre de démontrer la conformité du produit aux exigences applicables avant sa commercialisation.

---

## 4.12 Développeur embarqué

**Pôle :** Développement logiciel  
**Intervention :** Firmware et logiciel embarqué.

### Mission

Développer le logiciel embarqué permettant aux composants matériels de collecter, traiter et transmettre les informations nécessaires au fonctionnement de la solution.

### Responsabilités principales

- Développer le firmware.
- Gérer la lecture des capteurs.
- Traiter les données collectées.
- Gérer les communications réseau.
- Implémenter les mécanismes de transmission.
- Gérer les erreurs et pertes de connexion.
- Collaborer avec les équipes backend et électronique.
- Participer aux tests d'intégration.

### Compétences techniques

- C et C++.
- Programmation embarquée.
- ESP32.
- Environnements de développement embarqués.
- Gestion des capteurs.
- Wi-Fi.
- HTTP ou MQTT.
- Gestion mémoire et ressources.
- Débogage matériel et logiciel.

### Compétences méthodologiques et comportementales

- Rigueur.
- Capacité de diagnostic.
- Documentation.
- Travail en équipe.
- Approche orientée fiabilité.

### Tâches Gantt et livrables

- 7.1 — Développement firmware, sous réserve de Go/No-Go.
- Contribution aux validations techniques du banc de test selon le périmètre retenu.

### Interfaces

Architecte IoT, Ingénieur électronique, Développeur Backend et Ingénieur QA.

### Contribution à la réussite

Assurer le fonctionnement fiable des composants embarqués et la collecte correcte des données.

---

## 4.13 Développeur Backend

**Pôle :** Développement logiciel  
**Intervention :** Services serveur et gestion des données.

### Mission

Développer les services backend nécessaires à la réception, au traitement, au stockage et à la mise à disposition des données issues des équipements connectés.

### Responsabilités principales

- Concevoir les services backend.
- Développer les API.
- Gérer les échanges avec les équipements.
- Concevoir les mécanismes de stockage.
- Gérer les utilisateurs et leurs accès.
- Assurer la cohérence des données.
- Mettre en œuvre les règles métier.
- Collaborer avec les équipes embarquées et mobiles.
- Participer aux tests d'intégration.

### Compétences techniques

- Développement backend.
- Conception d'API REST.
- Bases de données relationnelles ou documentaires.
- Gestion des données.
- Authentification.
- Sécurité applicative.
- Architecture serveur.
- Tests automatisés.
- Documentation technique.

### Compétences méthodologiques et comportementales

- Esprit d'analyse.
- Rigueur.
- Maintenabilité du code.
- Documentation.
- Collaboration technique.

### Tâches Gantt et livrables

- 7.2 — Développement cloud, backend et API, sous réserve de Go/No-Go.

### Interfaces

Architecte IoT, Développeur embarqué, Développeur Mobile, Expert cybersécurité et Ingénieur QA.

### Contribution à la réussite

Garantir la disponibilité, la cohérence et la sécurité des données nécessaires au fonctionnement de la solution.

---

## 4.14 Développeur Mobile

**Pôle :** Développement logiciel  
**Intervention :** Application utilisateur.

### Mission

Développer l'application permettant aux utilisateurs d'interagir avec la solution, de consulter les informations et d'accéder aux fonctionnalités prévues.

### Responsabilités principales

- Développer l'application mobile.
- Intégrer les maquettes UX/UI.
- Connecter l'application aux API.
- Afficher les données collectées.
- Implémenter les fonctionnalités utilisateur.
- Gérer les états d'erreur.
- Assurer la cohérence de l'expérience.
- Participer aux tests fonctionnels.

### Compétences techniques

- Développement mobile.
- Intégration d'API.
- Gestion des interfaces.
- Gestion des états applicatifs.
- Authentification.
- Tests applicatifs.
- Débogage.
- Principes d'accessibilité.

### Compétences méthodologiques et comportementales

- Sens du détail.
- Respect des maquettes.
- Orientation utilisateur.
- Capacité à collaborer.
- Rigueur.

### Tâches Gantt et livrables

- 7.3 — Développement de l'application mobile, sous réserve de Go/No-Go.

### Interfaces

UX/UI Designer, Product Manager, Développeur Backend et Ingénieur QA.

### Contribution à la réussite

Permettre aux utilisateurs d'accéder simplement aux fonctionnalités et informations proposées par le produit.

---

## 4.15 Ingénieur QA

**Pôle :** Qualité logicielle et validation  
**Intervention :** Tests, intégration et validation.

### Mission

Vérifier que les composants et fonctionnalités du produit répondent aux exigences définies et fonctionnent correctement dans les conditions prévues.

### Responsabilités principales

- Définir les stratégies de test.
- Préparer les plans de validation.
- Concevoir les scénarios de test.
- Réaliser les tests fonctionnels.
- Réaliser les tests d'intégration.
- Identifier et documenter les anomalies.
- Suivre leur correction.
- Vérifier les critères d'acceptation.
- Contribuer à la validation du produit.

### Compétences techniques

- Assurance qualité logicielle.
- Tests fonctionnels.
- Tests d'intégration.
- Tests API.
- Automatisation des tests.
- Gestion des anomalies.
- Outils de suivi de bugs.
- Analyse des résultats.

### Compétences méthodologiques et comportementales

- Rigueur.
- Esprit critique.
- Méthode.
- Capacité à reproduire et isoler les défauts.
- Communication claire.

### Tâches Gantt et livrables

- 7.5 — Intégration système et tests, sous réserve de Go/No-Go.
- Contribution à 7.6 — Tests utilisateurs bêta.

### Interfaces

Architecte IoT, Développeur embarqué, Développeur Backend, Développeur Mobile, UX Researcher et Chef de projet.

### Contribution à la réussite

Réduire les défauts, vérifier la conformité fonctionnelle et améliorer la fiabilité globale du produit.

---

## 4.16 Responsable marketing

**Pôle :** Stratégie commerciale  
**Intervention :** Préparation du lancement commercial.

### Mission

Définir la stratégie de mise sur le marché et préparer le positionnement commercial du produit.

### Responsabilités principales

- Définir le positionnement.
- Identifier les segments cibles.
- Étudier les canaux de distribution.
- Participer à la définition de la politique tarifaire.
- Préparer les messages marketing.
- Définir les actions de communication.
- Construire le plan de lancement.
- Coordonner les supports commerciaux.

### Compétences techniques

- Marketing stratégique.
- Marketing produit.
- Étude de positionnement.
- Analyse de marché.
- Stratégie tarifaire.
- Communication.
- Marketing digital.
- Distribution et canaux commerciaux.

### Compétences méthodologiques et comportementales

- Créativité.
- Vision commerciale.
- Capacité d'analyse.
- Communication.
- Orientation client.

### Tâches Gantt et livrables

- 9.1 — Stratégie de lancement, prix, canaux et marketing, sous réserve de Go/No-Go.

### Interfaces

Product Manager, Analyste marché, Chef de projet et Responsable support.

### Contribution à la réussite

Préparer les conditions de commercialisation et assurer la cohérence entre la proposition de valeur et le marché ciblé.

---

## 4.17 Responsable support

**Pôle :** Accompagnement et service client  
**Intervention :** Préparation du support après commercialisation.

### Mission

Préparer l'organisation nécessaire à l'assistance des utilisateurs et au traitement des demandes après la mise sur le marché.

### Responsabilités principales

- Définir les besoins de support.
- Préparer les procédures d'assistance.
- Structurer les niveaux de prise en charge.
- Préparer les supports de formation.
- Définir les procédures d'escalade.
- Identifier les questions récurrentes.
- Collaborer avec les équipes techniques.
- Préparer les outils de suivi des incidents.

### Compétences techniques

- Support client.
- Gestion des incidents.
- Documentation utilisateur.
- Procédures de diagnostic.
- Outils de ticketing.
- Formation.
- Gestion de la satisfaction client.

### Compétences méthodologiques et comportementales

- Écoute.
- Pédagogie.
- Patience.
- Organisation.
- Gestion des situations difficiles.
- Communication.

### Tâches Gantt et livrables

- 9.2 — Formation support et service après-vente, sous réserve de Go/No-Go.

### Interfaces

Responsable marketing, Développeurs, Ingénieur QA, Ingénieur industrialisation et Chef de projet.

### Contribution à la réussite

Préparer un accompagnement utilisateur fiable et assurer la continuité du service après commercialisation.

---

# 5. Matrice de couverture des compétences

La matrice suivante synthétise la couverture fonctionnelle des principaux domaines de compétence.

| Domaine | Profils principalement concernés |
|---|---|
| Pilotage et coordination | Chef de projet |
| Études de marché | Analyste marché |
| Recherche utilisateur | UX Researcher |
| Conception UX/UI | UX/UI Designer |
| Stratégie et définition produit | Product Manager |
| Architecture IoT | Architecte IoT |
| Achats et fournisseurs | Acheteur |
| Industrialisation | Ingénieur industrialisation |
| Cybersécurité et RGPD | Expert cybersécurité |
| Électronique et prototypage | Ingénieur électronique |
| Conformité réglementaire | Ingénieur conformité |
| Firmware et embarqué | Développeur embarqué |
| Backend et API | Développeur Backend |
| Application mobile | Développeur Mobile |
| Tests et validation | Ingénieur QA |
| Lancement commercial | Responsable marketing |
| Support et assistance | Responsable support |

# 6. Interfaces et dépendances entre profils

Le projet nécessite une collaboration continue entre les métiers.

Les principales interfaces sont les suivantes :

- Le Chef de projet coordonne l'ensemble des profils et centralise le suivi.
- L'Analyste marché et l'UX Researcher alimentent les décisions du Product Manager.
- Le Product Manager transforme les enseignements des études en priorités fonctionnelles.
- L'Architecte IoT coordonne les choix d'architecture avec les métiers électroniques et logiciels.
- L'Ingénieur électronique et le Développeur embarqué travaillent conjointement sur les composants matériels et leur pilotage logiciel.
- Le Développeur Backend et le Développeur Mobile assurent la continuité entre les données et l'expérience utilisateur.
- L'Expert cybersécurité intervient sur les choix d'architecture et de développement.
- L'Ingénieur QA vérifie les composants et leur intégration.
- L'Acheteur et l'Ingénieur industrialisation contribuent à la maîtrise des coûts et des contraintes industrielles.
- L'Ingénieur conformité prépare les exigences réglementaires.
- Le Responsable marketing et le Responsable support préparent les conditions de lancement et d'accompagnement.

# 7. Mobilisation des ressources par phase

| Phase | Profils principalement mobilisés | Statut |
|---|---|---|
| 1. Lancement et cadrage | Chef de projet | Prévue |
| 2. Recherche | Analyste marché, UX Researcher, Chef de projet | Prévue |
| 3. Idéation et modèle économique | UX/UI Designer, Product Manager, Chef de projet | Prévue |
| 4. Étude de faisabilité | Architecte IoT, Acheteur, Ingénieur industrialisation, Expert cybersécurité, Ingénieur électronique | Prévue |
| 5. PMP et décision | Chef de projet, Product Manager | Prévue |
| 6. Conception détaillée | Architecte IoT, UX/UI Designer, Ingénieur électronique, Chef de projet | Conditionnelle |
| 7. Développement | Développeur embarqué, Backend, Mobile, Ingénieur QA, UX Researcher | Conditionnelle |
| 8. Certification et industrialisation | Ingénieur conformité, Ingénieur industrialisation | Conditionnelle |
| 9. Préparation commerciale | Responsable marketing, Responsable support, Ingénieur industrialisation | Conditionnelle |
| 10. Pilotage | Chef de projet | Transversale |

La mobilisation effective des profils après la phase de faisabilité devra être confirmée à la suite de la décision Go/No-Go.

# 8. Hypothèses et limites

Les éléments suivants doivent être considérés comme des hypothèses de planification et non comme des décisions techniques définitivement validées.

1. Les profils décrivent des fonctions professionnelles et non des personnes déjà recrutées ou affectées.
2. Les compétences techniques détaillées représentent les aptitudes attendues pour exercer les fonctions décrites.
3. Le choix définitif des composants et protocoles reste soumis à l'étude de faisabilité.
4. Le protocole HTTP ou MQTT n'est pas encore arbitré.
5. Le banc de test est indépendant d'un réfrigérateur réel.
6. Aucun raccordement au secteur 230 V, au compresseur ou au circuit frigorifique n'est inclus dans le banc de test.
7. Les phases de développement, certification, industrialisation et commercialisation sont conditionnées à une décision favorable.
8. Les ressources, charges et budgets devront être confirmés dans les documents de planification correspondants.

# 9. Références documentaires

Les profils et leur mobilisation sont à lire conjointement avec :

- `01-framing/project-framing.md` — Cadrage du projet.
- `01-framing/research-plan.md` — Plan de recherche.
- `01-framing/roadmap.md` — Feuille de route.
- `01-framing/source.md` — Sources méthodologiques.
- `02-pmp/gantt-V2.xlsx` — Planning et tâches du projet.
- `02-pmp/resource-list.md` — Liste des ressources, à compléter.
- `02-pmp/risk-register.md` — Registre des risques, à compléter.

---

**Fin du document — Profils et compétences du projet Smart Fridge**
