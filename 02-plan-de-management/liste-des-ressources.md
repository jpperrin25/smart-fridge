# Liste des ressources - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 2.0     | 30-11-2026 | Version initiale : ressources par phase et par tâche |
| 2.1     | 15-12-2026 | Refonte alignée sur le Gantt V2 (version 2.12) : effectifs, quantités, matériel du banc d'essai, prestations externes et délais d'obtention rattachés à des tâches |

Ce document recense les ressources humaines, matérielles, logicielles et les prestations externes nécessaires au projet. Pour chaque ressource, il indique la quantité, la tâche du [Gantt](gantt.xlsx) qui l'utilise et la manière de l'obtenir. Les coûts associés sont chiffrés dans la [proposition de budget](budget.md).

Les ressources des phases 6 à 9 ne sont engagées qu'après une décision go favorable.

---

## 1. Ressources humaines

Les profils sont décrits dans le document [profils et compétences](profils-et-competences.md). Le projet mobilise 25 personnes, dont 9 recrutées après la décision go / no-go.

| Profil | Effectif | Origine | Période de mobilisation |
|---|---|---|---|
| Chef de projet | 1 | Interne | 26/10/2026 → 17/12/2027 |
| Product manager | 1 | Interne | 20/11/2026 → 17/12/2026 |
| Analyste marché | 1 | Interne | 29/10/2026 → 27/11/2026 |
| UX researcher | 1 | Interne | 06/11/2026 → 24/11/2026, puis 16/08/2027 → 24/09/2027 |
| UX/UI designer | 1 | Interne | 20/11/2026 → 24/11/2026, puis 21/12/2026 → 29/01/2027 |
| Architecte IoT | 1 | Interne | 30/11/2026 → 29/01/2027 |
| Ingénieur électronique | 2 | Interne | 30/11/2026 → 08/12/2026 (1 personne), puis 18/01/2027 → 04/06/2027 |
| Acheteur | 1 | Interne | 30/11/2026 → 04/12/2026, 15/03/2027 → 09/04/2027, 07/06/2027 → 27/08/2027 |
| Ingénieur industrialisation | 3 | Interne | 30/11/2026 → 03/12/2026 (1 personne), puis 07/06/2027 → 03/12/2027 |
| Expert cybersécurité | 1 | Interne | 30/11/2026 → 03/12/2026 |
| Ingénieur conformité | 1 | Interne | 16/08/2027 → 08/10/2027 |
| Développeur embarqué | 2 | Recrutement (6.1) | 15/03/2027 → 02/07/2027 |
| Développeur backend | 2 | Recrutement (6.1) | 17/02/2027 → 08/06/2027 |
| Développeur mobile | 2 | Recrutement (6.1) | 17/02/2027 → 08/06/2027 |
| Ingénieur QA | 3 | Recrutement (6.1) | 05/07/2027 → 13/08/2027 |
| Responsable marketing | 1 | Interne | 27/09/2027 → 19/11/2027 |
| Responsable support | 1 | Interne | 25/10/2027 → 19/11/2027 |

---

## 2. Postes de travail et outils logiciels

| Ressource | Quantité | Utilisateurs | Tâches | Obtention |
|---|---|---|---|---|
| Ordinateur portable professionnel | 25 | Tous les profils | Toutes | 16 existants ; 9 commandés pendant le recrutement (6.1) pour les recrues |
| Suite collaborative et visioconférence | 25 comptes | Tous les profils | Toutes | Licences existantes de l'entreprise |
| Outil de gestion de projet et de suivi des tâches | 25 comptes | Tous les profils | 1.1 → 10.1 | Licence existante |
| Outil d'enquête en ligne | 1 licence | UX researcher | 2.3, 7.6 | Abonnement souscrit au démarrage de 2.3 |
| Outil de conception d'interface et de prototypage | 1 licence | UX/UI designer | 3.1, 6.3 | Licence existante |
| Environnement de développement ESP32 | 3 postes | Architecte IoT, ingénieurs électroniques | 4.1 | Logiciel libre, installé sur les postes existants |
| Logiciel de conception électronique (CAO) | 2 licences | Ingénieurs électroniques | 6.4 | Licences existantes du bureau d'études |
| Logiciel de conception mécanique (CAO 3D) | 2 licences | Ingénieurs électroniques | 6.4 | Licences existantes du bureau d'études |
| Dépôt de code hébergé avec intégration continue | 10 comptes | Architecte IoT, développeurs, ingénieurs QA | 6.6 → 7.5 | Mis en place en 6.6 |
| Outil de test automatisé et de suivi des anomalies | 10 comptes | Développeurs, ingénieurs QA | 7.1 → 7.5 | Mis en place en 6.6 |
| Outil de supervision et de journalisation du cloud | 1 | Architecte IoT, développeurs backend | 7.2 → 9.5 | Mis en place en 6.6 |
| Outil de ticketing du support | 1 environnement de formation | Responsable support | 9.2 | Paramétré pendant 9.2 |

---

## 3. Matériel du banc d'essai

Le banc d'essai sert à la preuve de concept de la tâche 4.1. Il reproduit la chaîne capteur → ESP32 → Wi-Fi → application, sans raccordement au secteur 230 V ni à un réfrigérateur réel.

| Ressource | Quantité | Usage |
|---|---|---|
| Carte ESP32 DevKit | 2 (dont 1 de secours) | Lecture du capteur et transmission Wi-Fi |
| Sonde de température étanche DS18B20 | 2 (dont 1 de secours) | Mesure de la température |
| Résistance de 4,7 kΩ | 2 | Résistance de tirage du bus de la sonde |
| Breadboard | 1 | Montage sans soudure |
| Lot de fils de connexion | 1 | Câblage |
| Câble USB et alimentation USB 5 V | 1 | Alimentation basse tension de la carte |
| LED et buzzer | 1 de chaque | Alerte locale en cas de dépassement de seuil |
| Écran OLED 0,96 pouce (I2C) | 1 | Affichage local de la température |
| Multimètre | 1 | Contrôle du câblage |
| Serveur de test (HTTP ou broker MQTT) | 1 | Réception des données, installé sur un poste existant |
| Documentation technique de la plateforme frigorifique existante | 1 | Contraintes d'intégration (place disponible, alimentation, températures) |

**Obtention :** stock du bureau d'études, disponible dès le démarrage de la tâche 4.1.

---

## 4. Matériel de prototypage et de tests

| Ressource | Quantité | Tâches | Obtention |
|---|---|---|---|
| Réfrigérateurs de la plateforme existante | 20 | 7.4 → 8.1 | Prélevés sur la production de l'entreprise |
| Pièces mécaniques d'intégration (supports, fixations, faisceaux) | 20 jeux | 7.4 | Commandées en 6.7 |
| Kits de composants des modules connectés (microcontrôleur Wi-Fi, capteurs de température, capteur d'ouverture de porte, caméra intérieure, écran tactile, alimentation) | 20, plus 10 % de pièces de rechange | 7.4 | Commandés en 6.7 |
| Cartes électroniques prototypes | 22 | 7.4 | Fabriquées par un sous-traitant, commandées en 6.7 |
| Postes de laboratoire électronique (oscilloscope, alimentation de laboratoire, station de soudage) | 2 | 6.4, 7.4 | Existants au bureau d'études |
| Smartphones de test (3 Android, 3 iOS) | 6 | 7.3, 7.5, 7.6 | Commandés pendant 6.6 |
| Environnements cloud (développement, recette, bêta, production) | 4 | 6.6 → 9.5 | Créés en 6.6 chez un hébergeur cloud |

Les 20 prototypes sont répartis ainsi : 5 pour les tests système (7.5), 3 échantillons pour le laboratoire de certification (8.1) et 12 pour la bêta (7.6), soit 10 foyers et 2 appareils de remplacement.

---

## 5. Matériel industriel

| Ressource | Quantité | Tâches | Obtention |
|---|---|---|---|
| Outillage de montage des modules connectés | 1 jeu (1 ligne adaptée) | 8.2 | Conçu et fabriqué en 8.2 |
| Banc de test de fin de ligne (contrôle des modules et de la connexion Wi-Fi) | 1 | 8.2 → 9.3 | Conçu et fabriqué en 8.2 |
| Kits de composants de présérie | 100 | 8.4 | Commandés en 8.3 |
| Kits de composants de série initiale | 1 000 | 9.3 | Commandés en 8.3 |
| Stock initial de pièces détachées pour le service après-vente | 50 modules | 9.2 | Prélevés sur la commande de série initiale (8.3) |
| Emballages de la série initiale | 1 000 | 9.3 | Emballages de la plateforme existante, adaptés en 8.2 |
| Réfrigérateurs de démonstration pour la formation | 2 | 9.2 | Prélevés sur la présérie (8.4) |
| Supports de formation du service après-vente | 1 jeu | 9.2 | Rédigés en 9.2 |

---

## 6. Prestations externes

| Prestation | Volume | Tâches | Délai |
|---|---|---|---|
| Fournisseurs de composants déjà référencés | Offres, prix et délais | 4.2 | 5 jours (HP-14) |
| Panel d'enquête : recrutement des participants aux entretiens et diffusion du questionnaire | 15 à 20 entretiens, 300 à 500 répondants | 2.3 | Quelques jours (HP-14) |
| Études sectorielles payantes | 2 rapports | 2.1 | Achat immédiat |
| Panel d'enquête : recrutement des foyers bêta-testeurs | 10 foyers | 7.6 | Recrutement lancé pendant 7.5 |
| Fabrication des cartes électroniques prototypes | 22 cartes | 6.7 | Inclus dans les 20 jours de 6.7 |
| Laboratoire de certification (CE, équipements radio, sécurité électrique, compatibilité électromagnétique) | 1 campagne d'essais, 3 échantillons | 8.1 | 8 semaines (HP-11) |
| Hébergement cloud | 4 environnements | 6.6 → 9.5 | Ouverture immédiate |

---

## 7. Délais d'obtention et tâches du Gantt

Chaque ressource dont l'obtention prend du temps dispose d'une tâche dédiée dans le Gantt, afin que son délai soit pris en compte dans le planning.

| Ressource | Délai | Tâche du Gantt |
|---|---|---|
| Recrutement des 9 développeurs et ingénieurs QA, et commande de leurs postes | 8 semaines | 6.1 — Constitution de l'équipe de développement |
| Environnements de développement, outils et cloud | 2 semaines | 6.6 — Mise en place des environnements de développement et de l'infrastructure cloud |
| Composants et cartes des prototypes | 4 semaines | 6.7 — Commande et réception des composants des prototypes |
| Composants de présérie et de série initiale | 12 semaines | 8.3 — Commande et réception des composants de présérie et de série initiale |
| Laboratoire de certification | 8 semaines | 8.1 — Certifications |
| Panel d'enquête | Quelques jours | Inclus dans 2.3 (HP-14) |

---

## 8. Mise à jour de la liste

Le chef de projet tient cette liste à jour dans le cadre de la tâche 10.1. Elle est révisée notamment :

- après chaque point de décision (D1 à D4) qui modifie le périmètre ;
- lorsqu'une personne est recrutée, remplacée ou indisponible ;
- lorsqu'un fournisseur ou un prestataire est retenu ;
- lorsque l'architecture technique (6.2) ou la nomenclature (6.4) est validée ;
- lorsqu'un risque du [registre des risques](registre-des-risques.md) modifie un besoin.

Toute modification est reportée dans le Gantt et dans le budget.

---

## 9. Hypothèses

1. Le matériel du banc d'essai est disponible dans le stock du bureau d'études.
2. Une seule ligne de production est adaptée pour intégrer les modules connectés.
3. La présérie compte 100 unités et la série initiale 1 000 unités. Le volume de la série initiale est confirmé par la stratégie de lancement (9.1).
4. Les ressources existantes (postes, licences, laboratoire électronique, locaux) sont mises à disposition du projet par l'entreprise.
5. Le choix entre HTTP et MQTT, arbitré sur le banc d'essai, ne modifie pas la liste du matériel.