# Proposition de valeur et modèle économique - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 15-12-2026 | Version initiale : proposition de valeur, concepts comparés, modèle de revenus, méthode de calcul de rentabilité et critères de la décision D2 |
| 1.1     | 15-12-2026 | Prise en compte des résultats de la recherche documentaire (prix concurrents, applications gratuites) |

Ce document correspond à la tâche 3.2 du [Gantt](../../02-plan-de-management/gantt.xlsx), menée par le product manager et l'analyste marché. Il s'appuie sur la [synthèse de recherche](synthese-de-recherche.md) (2.4) et sur les concepts issus des ateliers d'idéation (3.1). Il prépare le point de décision **D2 — Viabilité** de la [feuille de route](../feuille-de-route.md).

La proposition de valeur est formulée à partir des hypothèses du [document de cadrage](../document-de-cadrage.md). Les données chiffrées (prix, volumes, coûts) proviennent des tâches 2.1, 2.3 et 4.2 et sont reportées dans la section 6 lorsqu'elles sont disponibles. Conformément à l'hypothèse HP-14 du Gantt, le modèle économique repose sur une première estimation, affinée après la décision go / no-go.

---

## 1. Énoncé de la proposition de valeur

> Pour les foyers qui oublient ce que contient leur réfrigérateur et jettent des produits périmés, Smart Fridge est un réfrigérateur connecté qui suit le contenu, les quantités restantes et les dates limites, prévient avant qu'un produit ne se perde et propose des repas adaptés à ce qui est disponible. Il réduit le gaspillage et la charge mentale liée aux repas, à un prix situé entre les réfrigérateurs traditionnels et les modèles connectés haut de gamme.

Cet énoncé repose sur les hypothèses H-U1 (besoin réel), H-U3 (simplicité) et H-M2 (positionnement prix intermédiaire). Il est revu si la synthèse de recherche ne les confirme pas.

---

## 2. Value Proposition Canvas

### 2.1 Profil client

Le profil est complété avec les résultats de la recherche utilisateur. Les éléments ci-dessous sont les hypothèses de départ.

| Rubrique | Éléments supposés |
|---|---|
| **Tâches du client** | Faire les courses, ranger les produits, savoir ce qui reste, décider quoi cuisiner, adapter les quantités au nombre de personnes |
| **Problèmes** | Produits oubliés au fond du réfrigérateur, dates découvertes trop tard, achats en double, manque d'idées de repas, saisie fastidieuse dans les applications existantes |
| **Gains attendus** | Moins de gaspillage et d'argent perdu, repas décidés plus vite, courses mieux ciblées, information fiable sans effort de saisie |

### 2.2 Carte de valeur

| Rubrique | Éléments proposés |
|---|---|
| **Produits et services** | Réfrigérateur de la plateforme existante équipé de modules connectés ; application mobile ; service de recettes et de menus |
| **Solutions aux problèmes** | Inventaire avec quantités partielles et lots ; alertes DLC et DDM ; scan du code-barres pour limiter la saisie ; liste de courses des produits manquants |
| **Créateurs de gains** | Menu de la semaine qui utilise d'abord les produits à date proche ; recettes ajustées au nombre de personnes ; informations nutritionnelles lorsque les données existent ; alerte de température |

L'adéquation est jugée bonne si chaque problème majeur confirmé par la recherche trouve au moins une réponse dans la carte de valeur.

---

## 3. Concepts comparés

Les ateliers d'idéation produisent deux ou trois concepts. Deux concepts sont retenus pour l'évaluation économique. Ils s'appuient tous deux sur la plateforme frigorifique existante (hypothèse HP-12).

| Critère | Concept A — Écran intégré | Concept B — Application seule |
|---|---|---|
| Description | Écran tactile en façade, caméra intérieure, capteurs de température et d'ouverture de porte, application mobile | Capteurs de température et d'ouverture de porte, module Wi-Fi ; toutes les interactions passent par l'application mobile |
| Saisie des produits | Scan à l'écran du réfrigérateur ou avec le smartphone | Scan avec le smartphone uniquement |
| Coût de la nomenclature | Élevé (écran, caméra) | Faible |
| Différenciation en magasin | Forte : le produit se voit | Faible : la valeur n'est visible qu'à l'usage |
| Risques principaux | Coût, intégration mécanique en façade, consommation électrique | Adoption plus faible si l'utilisateur oublie d'ouvrir l'application |
| Positionnement prix | Haut de la fourchette intermédiaire | Bas de la fourchette intermédiaire |

La recherche documentaire montre que la fourchette intermédiaire n'est pas vide : des réfrigérateurs à caméra y sont vendus depuis 2017 entre 750 € et 1 000 €, et les modèles à écran dépassent 1 600 €. Le concept A doit donc rester sous ce seuil, et les deux concepts doivent se différencier par la fiabilité de l'inventaire (quantités partielles, lots, distinction DLC / DDM) plutôt que par la seule présence d'une caméra.

Le concept retenu en D2 est celui qui satisfait les critères de la section 7. Si les deux les satisfont, le concept dont le point mort est atteint le plus tôt est retenu.

---

## 4. Modèle de revenus

| Source | Description | Type | Hypothèse liée | Condition |
|---|---|---|---|---|
| R1 — Vente du réfrigérateur | Prix de vente supérieur à celui du modèle traditionnel équivalent | Ponctuel | H-E1 | Source principale, intégrée dans tous les scénarios |
| R2 — Abonnement de services | Menu de la semaine, informations nutritionnelles, historique détaillé ; fonctions de base gratuites | Récurrent | H-E2 | Retenue si au moins 25 % des intéressés sont prêts à payer (synthèse de recherche) |
| R3 — Partenariats avec des enseignes | Commission sur les commandes de courses passées depuis la liste de courses | Récurrent | H-E2, H-T2 | Uniquement si un accès officiel et autorisé existe ; exclue de la première version |

La revente des données des utilisateurs à des tiers est exclue, conformément au hors-périmètre du document de cadrage.

La recherche documentaire fragilise la source R2 : les applications anti-gaspillage concurrentes sont gratuites, avec achats intégrés (voir la [synthèse de recherche](synthese-de-recherche.md), section 3). Le modèle de référence repose donc sur R1 seule ; R2 n'est ajoutée qu'en scénario complémentaire, si le questionnaire atteint le seuil de 25 %.

---

## 5. Structure de coûts

| Catégorie | Postes | Type | Source de l'estimation |
|---|---|---|---|
| **Coûts fixes de développement** | Conception détaillée, développement, prototypes (phases 6 et 7) | Ponctuel | Charge du Gantt × coût journalier ([budget](../../02-plan-de-management/budget.md)) |
| **Coûts fixes de mise sur le marché** | Certifications, outillage de la ligne, présérie, stratégie de lancement (phases 8 et 9) | Ponctuel | Devis laboratoire, audit industriel (4.3), budget |
| **Coûts variables par appareil** | Composants des modules connectés, assemblage, emballage | Par unité | Prix catalogue des composants, puis consultation des fournisseurs (4.2) |
| **Coûts récurrents par appareil** | Hébergement cloud, mises à jour de sécurité, support | Par unité et par an | Tarifs publics d'hébergement, puis étude technique (4.1) et audit du support (4.3) |

Les coûts récurrents par appareil doivent être couverts sur toute la durée de support du produit. Les mises à jour de sécurité sont une obligation réglementaire (voir le [rapport de faisabilité](rapport-de-faisabilite.md), section 5).

---

## 6. Calcul de rentabilité

### 6.1 Formules

| Indicateur | Formule |
|---|---|
| Surcoût unitaire | Coût variable du modèle connecté − coût variable du modèle traditionnel |
| Marge unitaire | Prix de vente HT − coût variable par appareil − coûts récurrents actualisés sur la durée de support |
| Marge additionnelle | Marge unitaire du modèle connecté − marge unitaire du modèle traditionnel équivalent |
| Point mort (en unités) | Coûts fixes totaux ÷ marge additionnelle |
| Délai du point mort | Point mort ÷ ventes annuelles prévues |

### 6.2 Prévisions de ventes

Les ventes annuelles prévues sont exprimées en part du SOM estimé par l'étude de marché, selon trois scénarios :

| Scénario | Part du SOM atteinte | Utilisation |
|---|---|---|
| Prudent | 25 % | Vérifier que le projet ne met pas l'entreprise en difficulté |
| Central | 50 % | Scénario de référence pour la décision D2 |
| Optimiste | 75 % | Mesurer le potentiel maximal |

### 6.3 Paramètres à renseigner

| Paramètre | Source | Concept A | Concept B |
|---|---|---|---|
| Prix de vente HT | Fourchette de prix (2.1), prix acceptable (2.3) | — | — |
| Coût variable par appareil | Première estimation sur prix catalogue (3.2), confirmée par la consultation des fournisseurs (4.2) | — | — |
| Coûts récurrents par appareil et par an | Première estimation (3.2), confirmée par l'étude technique (4.1) | — | — |
| Coûts fixes totaux | Budget (5.6), première estimation en 3.2 | — | — |
| SOM du segment prioritaire | Étude de marché (2.1) | — | — |
| Taux de souscription à l'abonnement | Questionnaire (2.3) | — | — |

---

## 7. Critères de la décision D2 — Viabilité

La feuille de route pose la question : au moins un concept est-il économiquement viable ? La décision D2 est favorable si au moins un concept réunit les trois conditions suivantes :

1. **Marge** : la marge unitaire est supérieure d'au moins 15 % à celle du modèle traditionnel équivalent (H-E1).
2. **Point mort** : il est atteint en trois ans au plus dans le scénario central.
3. **Prix** : le prix de vente se situe dans la fourchette intermédiaire identifiée par la recherche (H-M2).

| Situation | Décision |
|---|---|
| Au moins un concept réunit les trois conditions | Passage à l'étude de faisabilité (étape 7, phase 4) avec ce concept |
| Aucun concept viable, mais un levier identifié (prix, fonctionnalités, nomenclature) | Retour à l'idéation (étape 5) pour revoir les concepts |
| Aucun concept viable et aucun levier | Arrêt du projet, présenté au sponsor |

Les seuils sont proposés par l'équipe projet et validés par le sponsor avant le calcul.

---

## 8. Limites

- La décision D2 a lieu avant l'étude de faisabilité. Les coûts utilisés sont donc une première estimation. Ils sont confirmés en phase 4, et le rapport de faisabilité vérifie que la viabilité tient avec les coûts confirmés. Le budget détaillé (5.6) les remplace avant la décision go / no-go.
- Les prévisions de ventes reposent sur le SOM et sur des taux de conquête supposés. Une analyse de sensibilité accompagne le scénario central.
- Le coût des composants peut évoluer entre la consultation des fournisseurs (4.2) et la commande de série (8.3). Ce risque est suivi dans le [registre des risques](../../02-plan-de-management/registre-des-risques.md).
