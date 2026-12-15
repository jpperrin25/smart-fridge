# Feuille de route - Idéation et conception - Smart Fridge

| Version | Date       | Objet            |
| ------- | ---------- | ---------------- |
| 1.0     | 28-10-2026 | Version initiale |
| 1.1     | 15-12-2026 | Analyse concurrentielle placée après l'étude de marché, en parallèle de la recherche utilisateur |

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

Chaque niveau se termine par un **point de décision**. L'étape suivante ne démarre que si ce point est validé.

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
| Outils et méthodes | Recherche utilisateur : entretiens semi-directifs, questionnaire en ligne, personas, priorisation MoSCoW. Analyse concurrentielle : benchmark, analyse des avis clients, cartographie de positionnement, SWOT |
| Sorties            | Personas, fonctionnalités priorisées, besoins validés ou invalidés, carte de positionnement                                                           |
| Dépend de          | Étape 2 (segments prioritaires)                                                                                                                       |

Les deux analyses se déroulent **en parallèle**. L'analyse concurrentielle est confiée au même analyste que l'étude de marché : la placer après celle-ci limite le nombre de ressources mobilisées sans allonger la phase de recherche, puisqu'elle se termine avant la recherche utilisateur.

### Étape 4 - Synthèse et définition du problème utilisateur

| Élément            | Contenu                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| Pourquoi           | Transformer les données de recherche en un problème précis à résoudre                                 |
| Objectif           | Formuler les opportunités et les besoins prioritaires                                                 |
| Outils et méthodes | Affinity mapping, formulation « Comment pourrions-nous… ? », Value Proposition Canvas (profil client) |
| Sorties            | Synthèse de recherche, liste des opportunités priorisées                                              |
| Dépend de          | Étapes 2 et 3                                                                                         |

> **Point de décision D1 — Désirabilité.** Le besoin est-il confirmé sur au moins un segment rentable ?
> Si oui, le projet passe à l'idéation. Sinon, il revient à l'étape 2 avec d'autres segments, ou il est arrêté.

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
| Outils et méthodes | Prévisions de ventes, calcul du point mort      |
| Sorties            | Proposition de valeur, modèle économique, estimation de rentabilité par concept                  |
| Dépend de          | Étape 5                                                                                          |

> **Point de décision D2 — Viabilité.** Au moins un concept est-il économiquement viable ?
> Si oui, le projet passe à l'étude de faisabilité. Sinon, il revient à l'étape 5 ou il est arrêté.

### Étape 7 - Étude de faisabilité technique et opérationnelle

| Élément            | Contenu                                                                                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pourquoi           | Vérifier que l'entreprise peut concevoir, produire, sécuriser et maintenir le produit                                                                                      |
| Objectif           | Évaluer les technologies, la capacité industrielle, les fournisseurs, la sécurité et le support                                                                            |
| Outils et méthodes | Évaluation du niveau de maturité technologique (TRL), preuve de concept, consultation de fournisseurs, audit de capacité industrielle, analyse de risques sécurité et RGPD |
| Sorties            | Rapport de faisabilité, architecture de principe, contraintes de production et de support                                                                                  |
| Dépend de          | D2                                                                                                                                                                         |

> **Point de décision D3 — Faisabilité.** Le concept est-il réalisable dans des délais et des coûts acceptables ?
> Si oui, le projet passe à la définition du concept. Sinon, il revient à l'étape 5 ou il est arrêté.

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

> **Point de décision D4 — Go / no-go.** Le conseil d'administration autorise ou non le passage au développement.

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

| Étape                          | Dépend de | Validation attendue |
| ------------------------------ | --------- | ------------------- |
| 1. Lancement                   | —         | Cadrage validé      |
| 2. Étude de marché             | 1         | —                   |
| 3. Utilisateurs et concurrence | 2         | —                   |
| 4. Synthèse                    | 2, 3      | D1 Désirabilité     |
| 5. Idéation                    | D1        | —                   |
| 6. Valeur et modèle économique | 5         | D2 Viabilité        |
| 7. Faisabilité                 | D2        | D3 Faisabilité      |
| 8. Concept produit             | D3        | —                   |
| 9. Dossier go / no-go          | 8         | D4 Go / no-go       |