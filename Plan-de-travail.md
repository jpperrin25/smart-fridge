# Smart Fridge : documentation du plan de travail

## Présentation

Le projet Smart Fridge consiste à évaluer et à structurer le lancement d'un réfrigérateur connecté, afin de permettre au board d'une entreprise d'électroménager de prendre une décision go/no-go en connaissance de cause. Le projet ne vise pas la construction du produit. Il définit les actions à mener et examine la faisabilité et la viabilité de l'initiative.

---

## 0. Organisation du dépôt

Proposition d'arborescence 

```
smart-fridge/
├── README.md
├── 01-framing/
│   ├── project-framing.md
│   ├── research-plan.md
│   └── roadmap.md
├── 02-pmp/
│   ├── pmp-master.md
│   ├── gantt.xlsx
│   ├── profiles-and-skills.md
│   ├── resource-list.md
│   ├── budget.md
│   └── risk-register.md
└── 03-communication/
    ├── internal-communication.md
    └── executive-communication.md
```

---

## 1. Cadrage du projet

Cette phase ne vise pas à concevoir ou à valider le produit. Elle définit les conditions dans lesquelles un produit pertinent et réalisable pourrait être développé par la suite.

### 1.1 Document de cadrage

Le document de cadrage constitue la référence commune des parties prenantes. Il contient les éléments suivants.

- Le problème de départ : une entreprise d'électroménager dont les marges diminuent et dont l'innovation ralentit
- Les hypothèses initiales
- Le périmètre du projet
- Les éléments explicitement hors périmètre
- Les parties prenantes et leurs attentes
- Les questions encore ouvertes

### 1.2 Plan de recherche

Le plan de recherche décrit les analyses à conduire ultérieurement, sans les exécuter. Chaque analyse est présentée avec son objectif, sa méthode et son livrable attendu.

| Analyse | Méthodes envisagées |
|---|---|
| Étude de marché | Sources sectorielles, estimation de la taille du marché |
| Recherche utilisateur | Entretiens, questionnaires, personas |
| Analyse concurrentielle | Benchmark, SWOT |
| Faisabilité technique et opérationnelle | Revue des technologies, étude des contraintes de production et de distribution |

L'ordre de réalisation, la durée estimée et les dépendances de chaque analyse sont également précisés.

### 1.3 Roadmap de haut niveau

La roadmap liste les grandes étapes de l'idéation et de la conception. Pour chaque étape, elle indique la raison d'être, l'objectif visé et les outils ou méthodes courants. Elle présente ensuite l'enchaînement des étapes, ce qui doit être validé en premier et pourquoi, ainsi que les points de décision.

---

## 2. Project Management Plan (PMP)

Le PMP s'inspire des cadres reconnus, notamment PMBOK et PRINCE2. Il se compose d'un document maître léger, qui décrit l'approche globale et renvoie vers des documents spécialisés.

### 2.1 Document maître

Le document maître présente l'approche de gestion de projet, la gouvernance (rôles, instances de décision, circuit de validation), la gestion du changement et du versionnage. Il référence l'ensemble des documents de support.

### 2.2 Gestion du temps : Gantt

Le Gantt est construit à partir du fichier `Gantt_Smart_Fridge.xlsx`. Il structure les phases et les tâches, du cadrage jusqu'à la livraison, et fait apparaître les éléments suivants.

- Les dépendances et les liens logiques
- Les activités en parallèle
- Les jalons et les points de décision
- Les hypothèses de durée, d'enchaînement et de staffing
- La préparation des deux communications
- Les contraintes de ressources, de budget et de risques

La première version reflète le raisonnement initial. Elle est révisée au fil de l'avancement du projet.

### 2.3 Ressources humaines

L'analyse du travail à réaliser permet d'identifier les compétences et les profils nécessaires. Le document `profiles-and-skills.md` est structuré en personas, à raison d'une persona par page. Chaque persona décrit le rôle, les responsabilités principales, les compétences clés et la contribution au projet.

Cette étape sert aussi de test de cohérence du planning. Si des tâches manquantes ou sous-estimées sont révélées, le Gantt est mis à jour.

### 2.4 Ressources matérielles

Le document `resource-list.md` prend la forme d'un tableau. Il recense les outils, technologies, équipements, services, formations et ateliers nécessaires, avec les quantités et les hypothèses de disponibilité. Les délais et les dépendances qui en découlent sont reportés dans le Gantt.

### 2.5 Gestion des coûts

La proposition de budget repose sur des fourchettes de prix réalistes, classées par catégories. Elle distingue les dépenses ponctuelles des dépenses récurrentes et justifie les choix effectués. Les échéances et contraintes budgétaires sont reportées dans le Gantt. L'évaluation porte sur la cohérence et la pertinence, non sur l'exactitude des montants.

### 2.6 Gestion des risques

Le registre des risques recense au moins cinq risques majeurs. Pour chacun, la probabilité et l'impact sont évalués, et une stratégie de mitigation est proposée. Lorsqu'un risque touche le planning, le budget, les ressources ou les compétences, les documents concernés sont mis à jour.

---

## 3. Communication

Deux communications sont produites, chacune adaptée à son public.

| Communication | Destinataire | Contenu |
|---|---|---|
| Interne | Équipe projet | Structure du projet, objectifs, approche de gestion |
| Exécutive | Membre du board | Demande de budget et justification |

Le ton et le niveau technique varient selon l'audience. La préparation de ces communications figure dans le Gantt.

---

## 4. Ordre de réalisation

1. Dépôt Git et arborescence
2. Document de cadrage
3. Plan de recherche, puis roadmap
4. PMP maître et première version du Gantt
5. Profils et compétences, puis liste des ressources
6. Budget
7. Registre des risques
8. Boucle de cohérence : mise à jour du Gantt, du budget, des ressources et des compétences
9. Communications interne et exécutive
10. Relecture finale et vérification de l'historique des commits

---

## 5. Vérifications avant le rendu

- Tous les livrables demandés dans le sujet sont présents
- Le Gantt reflète les ressources, le budget, les risques et les communications
- Les documents se référencent entre eux sans contradiction
- Les modifications sont lisibles dans l'historique Git