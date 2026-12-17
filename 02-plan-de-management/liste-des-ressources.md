# Liste des ressources - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 2.0     | 30-11-2026 | Version initiale : ressources par phase et par tâche |
| 2.1     | 15-12-2026 | Refonte alignée sur le Gantt V2 (version 2.12) : effectifs, quantités, matériel du banc d'essai, prestations externes et délais d'obtention rattachés à des tâches |
| 2.2     | 16-12-2026 | Document synthétisé ; origine de chaque quantité indiquée ; banc d'essai complété pour tester l'identification des produits ; arbitrages produit confiés au chef de projet après la décision go / no-go ; intervention de l'expert cybersécurité avant la certification ; commande des composants de série alignée sur le Gantt 2.19 (26 semaines dès la nomenclature) ; mobilisation de l'UX researcher et de l'analyste marché pour la levée des conditions (6.9, Gantt 2.21) |
| 2.3     | 17-12-2026 | Profils renommés selon les parties prenantes du document de cadrage : acheteur supply chain, responsable marketing et commercial |

Ce document recense les ressources humaines, matérielles, logicielles et les prestations externes du projet, avec leur quantité, la tâche du [Gantt](gantt.xlsx) qui les utilise et leur mode d'obtention. Les coûts sont chiffrés dans la [proposition de budget](budget.md). Les ressources des phases 6 à 9 ne sont engagées qu'après une décision go favorable.

---

## 1. Ressources humaines

Les profils sont décrits dans le document [profils et compétences](profils-et-competences.md). Le projet mobilise 25 personnes, dont 9 recrutées après la décision go / no-go.

| Profil | Effectif | Origine | Période de mobilisation |
|---|---|---|---|
| Chef de projet | 1 | Interne | 26/10/2026 → 17/12/2027 |
| Product manager | 1 | Interne | 20/11/2026 → 17/12/2026 |
| Analyste marché | 1 | Interne | 29/10/2026 → 27/11/2026, puis 18/01/2027 → 05/02/2027 |
| UX researcher | 1 | Interne | 06/11/2026 → 24/11/2026, 18/01/2027 → 05/02/2027, puis 16/08/2027 → 24/09/2027 |
| UX/UI designer | 1 | Interne | 20/11/2026 → 24/11/2026, puis 21/12/2026 → 29/01/2027 |
| Architecte IoT | 1 | Interne | 30/11/2026 → 29/01/2027 |
| Ingénieur électronique | 2 | Interne | 30/11/2026 → 08/12/2026 (1 personne), puis 18/01/2027 → 04/06/2027 |
| Acheteur supply chain | 1 | Interne | 30/11/2026 → 04/12/2026, puis 15/03/2027 → 10/09/2027 |
| Ingénieur industrialisation | 3 | Interne | 30/11/2026 → 03/12/2026 (1 personne), puis 07/06/2027 → 03/12/2027 |
| Expert cybersécurité | 1 | Interne | 30/11/2026 → 03/12/2026, puis 02/08/2027 → 13/08/2027 |
| Ingénieur conformité | 1 | Interne | 16/08/2027 → 08/10/2027 |
| Développeur embarqué | 2 | Recrutement (6.1) | 15/03/2027 → 02/07/2027 |
| Développeur backend | 2 | Recrutement (6.1) | 17/02/2027 → 08/06/2027 |
| Développeur mobile | 2 | Recrutement (6.1) | 17/02/2027 → 08/06/2027 |
| Ingénieur QA | 3 | Recrutement (6.1) | 05/07/2027 → 13/08/2027 |
| Responsable marketing et commercial | 1 | Interne | 27/09/2027 → 19/11/2027 |
| Responsable support | 1 | Interne | 25/10/2027 → 19/11/2027 |

*Origine* : les effectifs correspondent aux ETP du Gantt, un ETP par personne (hypothèse HP-15), et les périodes aux dates des tâches confiées à chaque profil. Les profils internes sont supposés disponibles aux dates indiquées, les recrutements sont limités à l'équipe de développement (HP-10).

Après la décision go / no-go, le chef de projet reprend les arbitrages de fonctionnalités du product manager pendant le développement et la bêta. La seconde période de l'expert cybersécurité correspond à un audit de sécurité du produit avant la certification (8.1), qui vérifie les exigences de cybersécurité des équipements radio ; sa durée de 10 jours ouvrés est une proposition de l'équipe.

---

## 2. Postes de travail et logiciels

| Ressource | Quantité | Tâches | Obtention |
|---|---|---|---|
| Ordinateur portable professionnel | 25 | Toutes | 16 existants ; 9 commandés pendant le recrutement (6.1) |
| Suite collaborative, visioconférence, gestion de projet | 25 comptes | 1.1 → 10.1 | Licences existantes |
| Outil d'enquête en ligne | 1 licence | 2.3, 6.9, 7.6 | Abonnement souscrit au démarrage de 2.3 |
| Outil de conception d'interface | 1 licence | 3.1, 6.3 | Licence existante |
| Environnement de développement ESP32 | 2 postes | 4.1 | Logiciel libre, installé sur les postes existants |
| Logiciels de CAO électronique et mécanique | 2 licences de chaque | 6.4 | Licences existantes du bureau d'études |
| Dépôt de code avec intégration continue, tests automatisés et suivi des anomalies | 10 comptes | 6.6 → 7.5 | Mis en place en 6.6 |
| Supervision et journalisation du cloud | 1 | 7.2 → 9.5 | Mis en place en 6.6 |
| Outil de ticketing du support | 1 environnement de formation | 9.2 | Paramétré pendant 9.2 |

*Origine* : 25 postes et comptes pour les 25 personnes de la section 1, dont 16 internes déjà équipés et 9 recrues. 2 postes ESP32 pour les 2 personnes de la tâche 4.1 (architecte IoT et ingénieur électronique). 2 licences de CAO pour les 2 ingénieurs électroniques. 10 comptes de développement pour l'architecte IoT, les 6 développeurs et les 3 ingénieurs QA. Les ressources existantes sont supposées mises à disposition du projet par l'entreprise.

---

## 3. Banc d'essai

Le banc d'essai sert à la preuve de concept de la tâche 4.1, sans raccordement au secteur 230 V ni à un réfrigérateur réel. Il reproduit deux chaînes : capteur de température → ESP32 → Wi-Fi → application, et lecture du code-barres → ESP32 → catalogue Open Food Facts → application. La seconde mesure le seuil de fiabilité de l'inventaire fixé pour la décision D3 dans la feuille de route.

| Ressource | Quantité | Usage |
|---|---|---|
| Carte ESP32 DevKit | 2 (dont 1 de secours) | Lecture des capteurs et transmission Wi-Fi |
| Sonde de température étanche DS18B20 et résistance de 4,7 kΩ | 2 de chaque (dont 1 de secours) | Mesure de la température |
| Module lecteur de codes-barres 1D et 2D (liaison série) | 2 (dont 1 de secours) | Lecture des codes EAN et des codes 2D des emballages |
| Écran OLED 0,96 pouce, LED et buzzer | 1 de chaque | Affichage et alerte locale |
| Breadboard, fils de connexion, câble et alimentation USB 5 V | 1 lot | Montage et alimentation basse tension |
| Multimètre | 1 | Contrôle du câblage |
| Serveur de test (HTTP ou broker MQTT) | 1 | Réception des données, sur un poste existant |
| Accès à l'API Open Food Facts | 1 | Fiche produit à partir du code-barres (licence ODbL, accès libre) |
| Lot de produits alimentaires emballés | 50 | Mesure du taux d'identification des produits |
| Documentation technique de la plateforme frigorifique existante | 1 | Contraintes d'intégration (place, alimentation, températures) |

**Obtention :** composants et multimètre issus du stock du bureau d'études ; produits de test achetés en grande surface au démarrage de 4.1.

*Origine* : chaque élément actif est doublé d'une unité de secours pour qu'une panne ne bloque pas une tâche de 7 jours ouvrés (proposition de l'équipe). Le lot de 50 produits est une hypothèse de l'équipe : chaque produit mal identifié retire 2 points au taux mesuré, le seuil de 90 % tolère donc au plus 5 erreurs. Le lot mélange produits frais, épicerie et surgelés.

---

## 4. Prototypes et tests

| Ressource | Quantité | Tâches | Obtention |
|---|---|---|---|
| Réfrigérateurs de la plateforme existante | 20 | 7.4 → 8.1 | Prélevés sur la production |
| Kits de composants des modules connectés et pièces mécaniques d'intégration | 22 | 7.4 | Commandés en 6.7 |
| Cartes électroniques prototypes | 22 | 7.4 | Sous-traitant, commandées en 6.7 |
| Postes de laboratoire électronique (oscilloscope, alimentation, station de soudage) | 2 | 6.4, 7.4 | Existants au bureau d'études |
| Smartphones de test (3 Android, 3 iOS) | 6 | 7.3, 7.5, 7.6 | Commandés pendant 6.6 |
| Environnements cloud (développement, recette, bêta, production) | 4 | 6.6 → 9.5 | Créés en 6.6 chez un hébergeur |

*Origine* : les 20 prototypes se répartissent en 5 pour les tests système (7.5), 3 échantillons pour le laboratoire de certification (8.1) et 12 pour la bêta (7.6), soit 10 foyers et 2 appareils de remplacement ; ces volumes sont des hypothèses de l'équipe. Les kits et les cartes comptent 10 % de pièces de rechange (20 + 2, proposition de l'équipe). Les 2 postes de laboratoire correspondent aux 2 ingénieurs électroniques. Les 6 smartphones couvrent les deux systèmes mobiles, avec trois versions chacun (proposition). Les 4 environnements cloud suivent la séparation usuelle entre développement, recette, bêta et production.

---

## 5. Industrialisation

| Ressource | Quantité | Tâches | Obtention |
|---|---|---|---|
| Outillage de montage des modules connectés | 1 jeu (1 ligne adaptée) | 8.2 | Conçu et fabriqué en 8.2 |
| Banc de test de fin de ligne | 1 | 8.2 → 9.3 | Conçu et fabriqué en 8.2 |
| Kits de composants de présérie | 100 | 8.4 | Commandés en 8.3 |
| Kits de composants et emballages de série initiale | 1 000 | 9.3 | Commandés en 8.3 ; emballages de la plateforme existante adaptés en 8.2 |
| Pièces détachées pour le service après-vente | 50 modules | 9.2 | Prélevées sur la série initiale |
| Réfrigérateurs de démonstration et supports de formation | 2 appareils, 1 jeu | 9.2 | Prélevés sur la présérie ; supports rédigés en 9.2 |

*Origine* : une seule ligne est adaptée (hypothèse HP-12, plateforme existante). La présérie de 100 unités et la série initiale de 1 000 unités sont des hypothèses de l'équipe, confirmées par la stratégie de lancement (9.1) ; 1 000 unités représentent environ deux mois de ventes du scénario central (50 % d'un SOM de 12 500 unités par an, soit environ 520 par mois, d'après la synthèse de recherche). Les 50 modules de rechange représentent 5 % de la série initiale (proposition de l'équipe).

---

## 6. Prestations externes

| Prestation | Volume | Tâches | Délai |
|---|---|---|---|
| Fournisseurs de composants déjà référencés | Offres, prix et délais | 4.2 | 5 jours (HP-14) |
| Panel d'enquête : entretiens et questionnaire | 15 à 20 entretiens, 300 à 500 répondants | 2.3, 6.9 | Quelques jours (HP-14) |
| Études sectorielles payantes | 2 rapports | 2.1 | Achat immédiat |
| Panel d'enquête : foyers bêta-testeurs | 10 foyers | 7.6 | Recrutement lancé pendant 7.5 |
| Fabrication des cartes prototypes | 22 cartes | 6.7 | Inclus dans 6.7 |
| Laboratoire de certification (CE, équipements radio, sécurité électrique, compatibilité électromagnétique) | 1 campagne, 3 échantillons | 8.1 | 8 semaines (HP-11) |
| Hébergement cloud | 4 environnements | 6.6 → 9.5 | Ouverture immédiate |

*Origine* : les volumes d'enquête reprennent le [plan de recherche](../01-cadrage/plan-de-recherche.md). Les 2 rapports sectoriels sont une proposition de l'équipe, en complément des résumés publics utilisés dans la synthèse de recherche. Les autres volumes reprennent les sections 4 et 5.

---

## 7. Délais d'obtention

Chaque ressource longue à obtenir dispose d'une tâche dédiée dans le Gantt.

| Ressource | Délai | Tâche du Gantt |
|---|---|---|
| Recrutement des 9 développeurs et ingénieurs QA, et commande de leurs postes | 8 semaines (HP-10) | 6.1 |
| Environnements de développement, outils et cloud | 2 semaines | 6.6 |
| Composants et cartes des prototypes | 4 semaines | 6.7 |
| Composants de présérie et de série initiale | 26 semaines (HP-20) | 8.3 |
| Laboratoire de certification | 8 semaines (HP-11) | 8.1 |

Le délai de 26 semaines de la tâche 8.3 correspond aux délais du marché pour les microcontrôleurs et les capteurs ([Avnet Silica, 3e trimestre 2026](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes)) ; la commande est passée dès la validation de la nomenclature (6.4). Le délai de 4 semaines de la tâche 6.7 suppose un achat des composants des prototypes en petites quantités sur le stock des distributeurs (HP-20). Ces deux points sont suivis dans le [registre des risques](registre-des-risques.md) (R4).

---

## 8. Mise à jour

Le chef de projet tient cette liste à jour (tâche 10.1) après chaque point de décision, changement d'équipe, choix de fournisseur, validation de l'architecture (6.2) ou de la nomenclature (6.4), et lorsqu'un risque modifie un besoin. Toute modification est reportée dans le Gantt et le budget.