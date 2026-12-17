# Feuille de route - Idéation et conception - Smart Fridge

| Version | Date       | Objet            |
| ------- | ---------- | ---------------- |
| 1.0     | 28-10-2026 | Version initiale |
| 1.1     | 15-12-2026 | Analyse concurrentielle placée après l'étude de marché, en parallèle de la recherche utilisateur |
| 1.2     | 16-12-2026 | Seuils chiffrés ajoutés aux points de décision D1 à D4, avec l'origine de chaque seuil ; décision sous condition définie ; dates des points de décision reportées depuis le Gantt |
| 1.3     | 17-12-2026 | Méthodes alignées sur le plan de recherche 1.3 : doublons retirés, renvoi au plan de recherche pour l'étude de faisabilité |

Ce document décrit les étapes clés de la phase d'idéation et de conception, leur ordre et leurs dépendances. Il indique ce qui doit être clarifié avant tout développement, ce qui doit être validé en premier, et pourquoi.

---

## 1. Principe de séquencement

Les incertitudes sont levées dans l'ordre suivant :

1. **Désirabilité** - existe-t-il un besoin réel ?
2. **Viabilité** - le projet est-il rentable ?
3. **Faisabilité** - l'entreprise peut-elle le réaliser ?

La désirabilité est validée en premier, parce que c'est la vérification la moins coûteuse et celle qui conditionne toutes les autres. Sans besoin avéré, un modèle économique ou une étude technique n'a pas d'objet.

La viabilité vient ensuite. Elle dépend des segments et des prix identifiés lors de la recherche.

La faisabilité arrive en dernier, parce que c'est l'étude la plus coûteuse et qu'elle doit porter sur un concept déjà orienté par les besoins et par le modèle économique. Les contraintes bloquantes, comme la réglementation sur les données ou la disponibilité des composants, sont toutefois repérées dès l'étude de marché pour éviter les mauvaises surprises en fin de parcours.

Chaque niveau se termine par un **point de décision**, avec des seuils chiffrés fixés à l'avance. L'étape suivante ne démarre que si ce point est validé.

**Décision sous condition.** Lorsque les données disponibles sont partielles, un point de décision peut être pris sous condition : l'étape suivante démarre, les seuils non vérifiés sont suivis, et la décision est réexaminée dès que les résultats manquants sont disponibles (hypothèse HP-17 du [Gantt](../02-plan-de-management/gantt.xlsx)).

---

## 2. Étapes

### Étape 1 - Lancement et alignement des parties prenantes

| Élément            | Contenu                                                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------------------- |
| Pourquoi           | Partager une compréhension commune du problème, des objectifs et des rôles avant d'engager des ressources |
| Objectif           | Valider le document de cadrage et l'organisation du projet                                                |
| Outils et méthodes | Réunion de lancement, charte projet, cartographie des parties prenantes                                   |
| Sorties            | [Document de cadrage](document-de-cadrage.md) validé, rôles attribués                                         |
| Dépend de          | —                                                                                                         |

### Étape 2 - Étude de marché

| Élément            | Contenu                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| Pourquoi           | Mesurer l'attractivité du marché et désigner les segments sur lesquels portent les analyses suivantes        |
| Objectif           | Identifier les segments prioritaires, les niveaux de prix pratiqués et les contraintes réglementaires         |
| Outils et méthodes | Recherche documentaire, TAM / SAM / SOM, segmentation, PESTEL (voir le [plan de recherche](plan-de-recherche.md)) |
| Sorties            | Segments prioritaires, fourchette de prix, contraintes réglementaires                                         |
| Dépend de          | Étape 1                                                                                                       |

### Étape 3 - Recherche utilisateur et analyse concurrentielle

| Élément            | Contenu                                                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pourquoi           | Vérifier que le besoin existe auprès des utilisateurs réels et mesurer l'espace disponible face aux concurrents sur les segments prioritaires          |
| Objectif           | Comprendre les usages, les attentes et les réticences des segments prioritaires, et identifier les axes de différenciation                            |
| Outils et méthodes | Recherche utilisateur : entretiens semi-directifs, questionnaire en ligne, personas, priorisation MoSCoW. Analyse concurrentielle : benchmark, cartographie de positionnement |
| Sorties            | Personas, fonctionnalités priorisées, besoins validés ou invalidés, carte de positionnement                                                           |
| Dépend de          | Étape 2 (segments prioritaires)                                                                                                                       |

Les deux analyses se déroulent **en parallèle**. L'analyse concurrentielle est confiée au même analyste que l'étude de marché : la placer après celle-ci limite le nombre de ressources mobilisées sans allonger la phase de recherche, puisqu'elle se termine avant la recherche utilisateur.

### Étape 4 - Synthèse et définition du problème utilisateur

| Élément            | Contenu                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| Pourquoi           | Transformer les données de recherche en un problème précis à résoudre                                 |
| Objectif           | Formuler les opportunités et les besoins prioritaires                                                 |
| Outils et méthodes | Affinity mapping, formulation « Comment pourrions-nous… ? », Value Proposition Canvas (profil client) |
| Sorties            | [Synthèse de recherche](synthese-recherche/synthese-de-recherche.md), liste des opportunités priorisées        |
| Dépend de          | Étapes 2 et 3                                                                                         |

> **Point de décision D1 — Désirabilité.** Le besoin est-il confirmé sur au moins un segment suffisant ?

| Condition | Seuil |
|---|---|
| Besoin confirmé | Au moins 50 % du segment jette un produit périmé ou oublié chaque semaine, et au moins la moitié des personnes interrogées en entretien citent spontanément l'oubli ou le gaspillage |
| Fonctionnalités confirmées | Au moins trois fonctionnalités Must ou Should jugées utiles par la majorité du segment |
| Marché suffisant | SOM d'au moins 10 000 unités par an |

*Origine des seuils* : seuils fixés par l'équipe projet. Le seuil de 10 000 unités se compare à l'estimation indicative de la synthèse de recherche, environ 12 500 unités par an : 2,5 millions de réfrigérateurs vendus par an en France (Gifam / GfK), × 10 % d'acheteurs intéressés (baromètre Qualitel-Ipsos), × 5 % de part de marché (hypothèse de l'équipe).

Si les trois conditions sont réunies, le projet passe à l'idéation. Si le besoin est confirmé sur un segment trop petit, il revient à l'étape 2 avec d'autres segments. Si le besoin n'est confirmé sur aucun segment, il est arrêté.

### Étape 5 - Idéation

| Élément            | Contenu                                                                    |
| ------------------ | -------------------------------------------------------------------------- |
| Pourquoi           | Explorer plusieurs réponses au problème avant d'en choisir une             |
| Objectif           | Produire puis sélectionner un nombre réduit de concepts de produit         |
| Outils et méthodes | Ateliers de brainstorming, matrice valeur / effort |
| Sorties            | Deux ou trois concepts décrits et comparés                                 |
| Dépend de          | D1                                                                         |

### Étape 6 - Proposition de valeur et modèle économique

| Élément            | Contenu                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| Pourquoi           | S'assurer que les concepts retenus peuvent générer une marge suffisante                          |
| Objectif           | Définir la proposition de valeur, le modèle de revenus et une première estimation de rentabilité |
| Outils et méthodes | Value Proposition Canvas, prévisions de ventes en trois scénarios (25 %, 50 % et 75 % du SOM), calcul de la marge unitaire et du point mort |
| Sorties            | Proposition de valeur, modèle économique, estimation de rentabilité par concept                  |
| Dépend de          | Étape 5                                                                                          |

> **Point de décision D2 — Viabilité.** Au moins un concept est-il économiquement viable ?

| Condition | Seuil |
|---|---|
| Marge | Marge unitaire supérieure d'au moins 15 % à celle du modèle traditionnel équivalent |
| Point mort | Atteint en trois ans au plus dans le scénario central (50 % du SOM) |
| Prix | Prix de vente compris entre celui d'un réfrigérateur traditionnel et celui des modèles connectés à écran |

*Origine des seuils* : la marge, le point mort et les trois scénarios de ventes sont proposés par l'équipe projet et validés par le sponsor avant le calcul. Les bornes de prix viennent de la synthèse de recherche : prix moyen d'un réfrigérateur traditionnel de 438 € à 486 € (Gifam / GfK, via LSA), modèles à écran à partir de 1 631 € (Samsung Family Hub).

Si au moins un concept réunit les trois conditions, le projet passe à l'étude de faisabilité avec ce concept. Si aucun concept n'est viable mais qu'un levier est identifié (prix, fonctionnalités, nomenclature), il revient à l'étape 5. Sinon, il est arrêté.

### Étape 7 - Étude de faisabilité technique et opérationnelle

| Élément            | Contenu                                                                                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pourquoi           | Vérifier que l'entreprise peut concevoir, produire, sécuriser et maintenir le produit                                                                                      |
| Objectif           | Évaluer les technologies, la capacité industrielle, les fournisseurs, la sécurité et le support                                                                            |
| Outils et méthodes | Preuve de concept avec évaluation du niveau de maturité technologique (TRL), consultation de fournisseurs, audit de capacité industrielle, analyse de risques sécurité et RGPD (voir le [plan de recherche](plan-de-recherche.md)) |
| Sorties            | Rapport de faisabilité, architecture de principe, contraintes de production et de support                                                                                  |
| Dépend de          | D2                                                                                                                                                                         |

> **Point de décision D3 — Faisabilité.** Le concept est-il réalisable dans des délais et des coûts acceptables ?

| Condition | Seuil |
|---|---|
| Maturité technique | Briques du marché (capteurs, connectivité, cloud) déjà utilisées dans des produits commercialisés (TRL 9) ; identification des produits par code-barres validée en laboratoire (TRL 4) par la preuve de concept ; la lecture des dates reste une fonctionnalité Could |
| Fiabilité de l'inventaire | Au moins 90 % des produits correctement identifiés lors de la preuve de concept |
| Coûts | Marge de D2 toujours atteinte avec les coûts des composants confirmés par les fournisseurs |
| Approvisionnement | Au moins deux fournisseurs qualifiés par composant critique, avec des délais de livraison compatibles avec le planning, commandes anticipées comprises |
| Production | Intégration des modules connectés sur la ligne existante, sans nouvelle ligne de production |
| Sécurité et données | Aucun écart bloquant vis-à-vis des exigences de cybersécurité des équipements radio et du RGPD |

*Origine des seuils* :
- **Maturité technique** : échelle TRL de la [Commission européenne](https://ec.europa.eu/research/participants/data/ref/h2020/wp/2014_2015/annexes/h2020-wp1415-annex-g-trl_en.pdf), où le TRL 4 correspond à une technologie validée en laboratoire et le TRL 9 à un système éprouvé en conditions réelles. Une preuve de concept sur banc d'essai ne peut pas viser plus haut que le TRL 4.
- **Fiabilité de l'inventaire** : aucune référence n'existe pour un réfrigérateur. Le seuil est fixé par analogie avec l'exactitude des stocks en logistique, où 90 % est considéré comme un bon niveau et 95 % comme un niveau d'excellence ([ISM, 2024](https://www.ismworld.org/supply-management-news-and-reports/news-publications/inside-supply-management-magazine/blog/2024/2024-03/the-monthly-metric-inventory-accuracy-rate/)). Il constitue un minimum pour la preuve de concept, à relever pour le produit final.
- **Approvisionnement** : le double approvisionnement évite qu'un fournisseur unique devienne un point de défaillance ; 39 % des entreprises l'appliquent à leurs composants ou matières premières (enquête risques McKinsey 2025, citée par [Amazon Business](https://business.amazon.com/en/blog/dual-sourcing)). Les délais du marché sont élevés : 26 semaines ou plus pour les microcontrôleurs et les capteurs ([Avnet Silica, 3e trimestre 2026](https://circuitdigest.com/news/mcu-and-sensor-lead-times-hit-26-weeks-as-chip-suppliers-weigh-more-price-hikes)). Ce risque est suivi dans le [registre des risques](../02-plan-de-management/registre-des-risques.md).
- **Production** : hypothèse HP-12 du Gantt (plateforme frigorifique existante) et tâche 8.2 (adaptation de la ligne de production).
- **Sécurité et données** : règlement délégué (UE) 2022/30, applicable depuis le 1er août 2025, et RGPD (voir la synthèse de recherche, section 5).

Si toutes les conditions sont réunies, le projet passe à la définition du concept. Si une condition n'est pas atteinte mais qu'un autre concept ou une autre solution technique peut la lever, il revient à l'étape 5. Sinon, il est arrêté.

### Étape 8 - Définition du concept produit

| Élément            | Contenu                                                           |
| ------------------ | ----------------------------------------------------------------- |
| Pourquoi           | Fixer ce qui sera développé, et ce qui ne le sera pas             |
| Objectif           | Définir le périmètre du produit minimum viable (MVP)              |
| Outils et méthodes | Cahier des charges fonctionnel, user stories, priorisation MoSCoW |
| Sorties            | Cahier des charges fonctionnel, périmètre du MVP                  |
| Dépend de          | D3                                                                |

### Étape 9 - Dossier de décision go / no-go

| Élément            | Contenu                                                                                      |
| ------------------ | -------------------------------------------------------------------------------------------- |
| Pourquoi           | Donner au conseil d'administration une vision consolidée pour qu'il décide d'investir ou non |
| Objectif           | Réunir les résultats, le budget, les risques et le planning de développement                 |
| Outils et méthodes | Business case, registre des risques, plan de management de projet, présentation au conseil   |
| Sorties            | Dossier go / no-go                                                                           |
| Dépend de          | Étape 8                                                                                      |

> **Point de décision D4 — Go / no-go.** Le conseil d'administration autorise-t-il le passage au développement ?

| Condition | Seuil |
|---|---|
| Décisions précédentes | D1, D2 et D3 favorables, ou conditions restantes identifiées avec leur date de levée |
| Rentabilité | Point mort de trois ans au plus dans le scénario central, recalculé avec le budget détaillé |
| Risques | Chaque risque majeur du registre dispose d'une action de mitigation et d'un responsable |
| Planning | Jalon « Prêt à commercialiser » compatible avec la réserve pour imprévus du Gantt |

*Origine des seuils* : le point mort reprend le seuil de D2 ; la réserve pour imprévus correspond aux 10 jours ouvrés de la tâche 9.4 du Gantt (hypothèse HP-16).

Si les conditions sont réunies, le conseil autorise le développement et débloque le budget. Sinon, il demande une révision du dossier ou arrête le projet.

---

## 3. Synthèse des dépendances

```mermaid
flowchart LR
    E1[1. Lancement] --> E2[2. Étude de marché]
    E2 --> E3[3. Utilisateurs et concurrence]
    E2 --> E4[4. Synthèse]
    E3 --> E4
    E4 --> D1{D1 Désirabilité}
    D1 -- oui --> E5[5. Idéation]
    D1 -- non --> E2
    E5 --> E6[6. Valeur et modèle économique]
    E6 --> D2{D2 Viabilité}
    D2 -- oui --> E7[7. Faisabilité]
    D2 -- non --> E5
    E7 --> D3{D3 Faisabilité}
    D3 -- oui --> E8[8. Concept produit]
    D3 -- non --> E5
    E8 --> E9[9. Dossier go / no-go]
    E9 --> D4{D4 Go / no-go}
```

| Étape                          | Dépend de | Validation attendue | Date prévue (Gantt) |
| ------------------------------ | --------- | ------------------- | ------------------- |
| 1. Lancement                   | —         | Cadrage validé      | 28-10-2026          |
| 2. Étude de marché             | 1         | —                   | —                   |
| 3. Utilisateurs et concurrence | 2         | —                   | —                   |
| 4. Synthèse                    | 2, 3      | D1 Désirabilité     | 19-11-2026          |
| 5. Idéation                    | D1        | —                   | —                   |
| 6. Valeur et modèle économique | 5         | D2 Viabilité        | 27-11-2026          |
| 7. Faisabilité                 | D2        | D3 Faisabilité      | 10-12-2026          |
| 8. Concept produit             | D3        | —                   | —                   |
| 9. Dossier go / no-go          | 8         | D4 Go / no-go       | 18-12-2026          |