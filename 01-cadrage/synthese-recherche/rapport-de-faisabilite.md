# Rapport de faisabilité - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 15-12-2026 | Version initiale : architecture de principe, protocole et critères des quatre volets de faisabilité, contraintes réglementaires et critères de la décision D3 |

Ce document correspond à la tâche 4.5 du [Gantt](../../02-plan-de-management/gantt.xlsx), rédigée par l'architecte IoT. Il consolide les quatre volets de l'étude de faisabilité, menés en parallèle (hypothèse HP-06) :

| Volet | Tâche | Responsable |
|---|---|---|
| Technique et preuve de concept (banc d'essai) | 4.1 | Architecte IoT, ingénieur électronique |
| Fournisseurs de composants | 4.2 | Acheteur |
| Capacité industrielle et support après-vente | 4.3 | Ingénieur industrialisation |
| Sécurité et conformité RGPD | 4.4 | Expert cybersécurité |

Il prépare le point de décision **D3 — Faisabilité** de la [feuille de route](../feuille-de-route.md) et traite les hypothèses H-T1, H-T3 et H-O1 à H-O3 du [document de cadrage](../document-de-cadrage.md).

Le document fixe, pour chaque volet, ce qui est vérifié, comment, et le seuil à atteindre. Les colonnes « Résultat » sont complétées à l'issue des tâches 4.1 à 4.4.

---

## 1. Concept évalué et architecture de principe

L'étude porte sur le concept retenu en D2 (voir la [proposition de valeur](proposition-de-valeur.md), section 3). L'architecture de principe comporte six couches :

| Couche | Rôle | Points à vérifier |
|---|---|---|
| Capteurs et électronique embarquée | Mesurer la température par zone et l'ouverture de porte ; pour le concept A, piloter l'écran et la caméra | Précision, consommation, intégration dans la plateforme existante |
| Connectivité | Transmettre les données au cloud par Wi-Fi | Fiabilité de la liaison, reprise après coupure, choix HTTP ou MQTT |
| Backend cloud | Règles métier : stock, lots, quantités, dates, alertes, historique | Sécurité, disponibilité, coût d'hébergement par appareil |
| Base de données | Produits de référence, lots, mouvements de stock, recettes, mesures de température | Distinction entre fiche produit et lot physique, sauvegardes |
| Services externes | Catalogue de produits par code-barres, lecture de date (code 2D ou OCR) | Couverture des données, conditions d'utilisation, solution de secours en cas de panne |
| Application et interface | Inventaire, scan, alertes, recettes, confirmation des quantités consommées | Rapidité de saisie, lisibilité, accessibilité |

Deux règles d'architecture s'appliquent dès la conception :

- une panne d'un service externe ne bloque jamais l'inventaire : la saisie manuelle reste disponible ;
- une suggestion de recette ne modifie jamais le stock sans confirmation de l'utilisateur.

---

## 2. Volet technique (4.1)

### 2.1 Preuve de concept sur le banc d'essai

Le banc d'essai reproduit la chaîne **capteur → ESP32 → Wi-Fi → serveur → application → alerte**, sans raccordement au secteur 230 V ni à un réfrigérateur réel. Son matériel est détaillé dans la [liste des ressources](../../02-plan-de-management/liste-des-ressources.md), section 3.

| Critère | Méthode | Seuil | Résultat |
|---|---|---|---|
| Précision de la mesure | Comparaison avec un thermomètre de référence, sonde placée entre 0 °C et 8 °C | Écart ≤ 0,5 °C | — |
| Fiabilité de la transmission | Envoi d'une mesure par minute pendant 24 heures | ≥ 99 % des mesures reçues | — |
| Délai d'alerte | Dépassement volontaire d'un seuil de température | Alerte affichée en moins d'une minute | — |
| Reprise après coupure | Coupure du Wi-Fi pendant 10 minutes | Reconnexion automatique, mesures de la coupure conservées et transmises | — |
| Choix du protocole | Comparaison HTTP et MQTT sur les quatre critères ci-dessus et sur la consommation | Protocole retenu et justifié | — |

### 2.2 Données produit et dates

Ces essais vérifient la faisabilité de la saisie simplifiée (opportunités O1 et O2 de la [synthèse de recherche](synthese-de-recherche.md)).

| Critère | Méthode | Seuil | Résultat |
|---|---|---|---|
| Reconnaissance des produits | Scan de 100 produits courants et recherche dans un catalogue ouvert | ≥ 80 % de produits reconnus avec nom et quantité corrects | — |
| Lecture de la date limite | Lecture par code 2D puis par OCR sur 50 emballages, comparée à une lecture manuelle | ≥ 70 % de dates lues correctement ; aucune date erronée enregistrée sans demande de confirmation | — |
| Quantités partielles | Scénario : ajout de 400 g, sortie confirmée de 200 g, correction à 300 g, sortie du reste | Stock final exact, historique complet, aucune modification avant confirmation | — |
| Conversion d'unités | Essais g / kg, ml / L, unités, et cas non convertibles | Conversions exactes ; conversion masse ↔ volume refusée sans règle connue | — |

Éléments déjà connus par la recherche documentaire (voir la [synthèse de recherche](synthese-de-recherche.md), section 6) :

- le catalogue Open Food Facts compte près d'un million de produits vendus en France, sous licence ODbL (usage commercial autorisé, avec citation de la source et partage des améliorations de la base) ;
- seul un tiers environ des produits du catalogue a un Nutri-Score, ce qui confirme le report de la fonction nutrition ;
- l'initiative GS1 Sunrise 2027 prépare la lecture en caisse des codes 2D, qui peuvent contenir la date limite : la part d'emballages concernés est mesurée sur l'échantillon de 50 emballages.

### 2.3 Niveau de maturité technologique

Chaque brique est évaluée sur l'échelle TRL. Le seuil retenu est le **TRL 4** (validation en laboratoire) pour les briques critiques : mesure et transmission de la température, scan du code-barres, gestion du stock. La lecture de la date par OCR peut rester au TRL 3 si une saisie confirmée est prévue en secours.

---

## 3. Volet fournisseurs (4.2)

La consultation porte sur les fournisseurs déjà référencés par l'entreprise (hypothèse HP-14).

| Critère | Seuil | Résultat |
|---|---|---|
| Nombre de fournisseurs pour chaque composant critique (microcontrôleur Wi-Fi, capteurs ; écran et caméra pour le concept A) | Au moins 2 | — |
| Délai de livraison en volume | ≤ 12 semaines, compatible avec la tâche 8.3 | — |
| Coût de la nomenclature des modules connectés | ≤ coût variable retenu en D2, majoré de 10 % | — |
| Disponibilité des composants dans le temps | Composants garantis disponibles sur la durée de production prévue | — |

---

## 4. Volet industriel et support après-vente (4.3)

| Hypothèse | Critère | Seuil | Résultat |
|---|---|---|---|
| H-O1 — Adaptation des lignes sans investissement majeur | Nombre de lignes à adapter et arrêt de production nécessaire | 1 ligne ; arrêt ≤ 2 semaines | — |
| | Investissement d'outillage | Compatible avec les coûts fixes retenus en D2 | — |
| H-O3 — Maintenance logicielle et support | Mise à jour à distance du firmware | Possible et sécurisée | — |
| | Diagnostic à distance par le service après-vente | Possible à partir des données de l'appareil | — |
| | Pièces détachées des modules | Remplaçables par un technicien du service après-vente | — |
| | Durée de support logiciel | Au moins 5 ans (voir section 5) | — |

---

## 5. Volet sécurité et conformité (4.4)

### 5.1 Données traitées

| Donnée | Exemple | Sensibilité | Mesure prévue |
|---|---|---|---|
| Compte utilisateur | Adresse e-mail, mot de passe | Personnelle | Authentification forte, mots de passe chiffrés |
| Inventaire et habitudes de consommation | Produits achetés, fréquence des repas | Personnelle | Minimisation, hébergement dans l'Union européenne |
| Allergies et régimes déclarés | Allergie aux arachides | Donnée de santé (catégorie particulière du RGPD) | Consentement explicite, saisie facultative, accès restreint |
| Mesures de température et d'ouverture de porte | Relevé horaire | Révèle la présence au domicile | Durée de conservation limitée |
| Données techniques de l'appareil | Version du firmware, journaux d'erreurs | Technique | Utilisées pour le support et les mises à jour |

Une analyse d'impact relative à la protection des données (AIPD) est réalisée si l'analyse 4.4 confirme qu'elle est requise, notamment en raison des données de santé.

### 5.2 Exigences réglementaires de cybersécurité

| Texte | Application au produit | Conséquence pour le projet |
|---|---|---|
| Règlement délégué (UE) 2022/30 de la directive sur les équipements radio | Applicable depuis le 1er août 2025 aux équipements radio connectés à Internet ; normes harmonisées EN 18031 | Exigences intégrées à la certification radio (tâche 8.1) |
| Cyber Resilience Act, règlement (UE) 2024/2847 | Principales obligations applicables à partir du 11 décembre 2027, soit avant le jalon « Prêt à commercialiser » (17/12/2027) | Sécurité dès la conception, gestion des vulnérabilités, mises à jour de sécurité pendant toute la période de support |
| RGPD | Traitement de données personnelles, dont des données de santé | Mesures de la section 5.1 |

### 5.3 Critères

| Critère | Seuil | Résultat |
|---|---|---|
| Communications chiffrées entre l'appareil, le cloud et l'application | 100 % des échanges | — |
| Mises à jour du firmware signées et vérifiées par l'appareil | Mécanisme défini dans l'architecture | — |
| Absence de mot de passe par défaut commun à tous les appareils | Identifiant unique par appareil | — |
| Exigences EN 18031 et Cyber Resilience Act identifiées | Liste complète transmise à l'architecture (6.2) et à la certification (8.1) | — |

---

## 6. Viabilité avec les coûts confirmés

La décision D2 repose sur une première estimation des coûts. Les volets fournisseurs et industriel les confirment. Le calcul de la [proposition de valeur](proposition-de-valeur.md), section 6, est refait avec :

- le coût de la nomenclature issu de la consultation des fournisseurs (4.2) ;
- l'investissement d'outillage issu de l'audit industriel (4.3) ;
- le coût d'hébergement par appareil issu de l'étude technique (4.1).

Les trois critères de la décision D2 doivent rester atteints.

---

## 7. Synthèse et critères de la décision D3 — Faisabilité

| Volet | Critère critique | Statut |
|---|---|---|
| Technique | Banc d'essai : précision, transmission, alerte et reprise atteignent leurs seuils | À vérifier |
| Technique | Reconnaissance des produits et quantités partielles atteignent leurs seuils | À vérifier |
| Fournisseurs | Au moins 2 fournisseurs et délai ≤ 12 semaines pour chaque composant critique | À vérifier |
| Industriel | Une seule ligne à adapter, investissement compatible avec D2 | À vérifier |
| Support | Mise à jour à distance et durée de support d'au moins 5 ans possibles | À vérifier |
| Sécurité | Exigences réglementaires identifiées et intégrables dans l'architecture | À vérifier |
| Viabilité | Critères D2 toujours atteints avec les coûts confirmés | À vérifier |

La feuille de route pose la question : le concept est-il réalisable dans des délais et des coûts acceptables ?

| Situation | Décision |
|---|---|
| Tous les critères critiques sont atteints | Passage à la définition du concept produit (étape 8, tâche 5.1) |
| Un critère non critique n'est pas atteint (par exemple la lecture de la date par OCR) | Passage à l'étape 8, avec la fonctionnalité concernée reportée et un plan d'action inscrit au registre des risques |
| Un critère critique n'est pas atteint | Retour à l'idéation (étape 5) pour adapter le concept, ou arrêt du projet |

---

## 8. Risques transmis au registre

Les risques suivants sont issus de l'étude de faisabilité et sont repris dans le [registre des risques](../../02-plan-de-management/registre-des-risques.md) (tâche 5.5) :

- données produit incomplètes dans les catalogues ouverts ;
- date limite non lisible automatiquement ;
- retard de livraison ou rupture d'un composant critique ;
- reprise de l'outillage si la bêta impose de modifier le produit ;
- non-conformité aux exigences de cybersécurité lors de la certification ;
- fuite de données personnelles, dont des données de santé.
