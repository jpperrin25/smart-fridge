# Plan de management de projet - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 16-12-2026 | Version initiale : approche de management, gouvernance, documents supports, pilotage et gestion des changements |
| 1.1     | 17-12-2026 | Sponsor membre de la Direction générale |

Ce document est le point d'entrée du plan de management de projet. Il décrit comment le projet Smart Fridge est organisé, gouverné et contrôlé, et renvoie aux documents supports qui détaillent chaque domaine. L'ensemble s'inspire du PMBOK pour les domaines de management et de PRINCE2 pour le découpage en étapes et la gouvernance.

---

## 1. Objet du projet

Le projet évalue puis prépare le lancement d'un réfrigérateur connecté qui suit le contenu, les quantités et les dates limites des produits, afin de réduire le gaspillage alimentaire. Il s'appuie sur une plateforme frigorifique existante de l'entreprise : seuls les modules connectés (électronique, capteurs, logiciel) sont conçus.

Le problème, les hypothèses, le périmètre et le hors-périmètre sont définis dans le [document de cadrage](../01-cadrage/document-de-cadrage.md).

| Repère | Valeur | Source |
|---|---|---|
| Début du projet | 26/10/2026 | Gantt, hypothèse HP-01 |
| Décision go / no-go | 18/12/2026 | Gantt, hypothèse HP-14 |
| Jalon « Prêt à commercialiser » | 17/12/2027 | Gantt, tâche 9.5 |
| Charge totale | 1 455,64 jours-homme | Gantt |
| Budget demandé après la décision go / no-go | 856 278 € | Budget |

---

## 2. Approche de management

Le projet combine deux approches, selon le niveau d'incertitude de chaque phase.

| Période | Approche | Justification |
|---|---|---|
| Cadrage, recherche, idéation, faisabilité (phases 1 à 5) | Étapes séquencées, chacune close par un point de décision (D1 à D4) | Lever les incertitudes dans l'ordre désirabilité, viabilité, faisabilité, avant d'engager des ressources importantes (principe de management par étapes de PRINCE2) |
| Développement du logiciel (phase 7) | Sprints de deux semaines | Les besoins détaillés évoluent avec les retours de test ; les sprints permettent de les intégrer (hypothèse HP-07) |
| Matériel, certification et industrialisation (phases 6, 8 et 9) | Planification prédictive | Délais fournisseurs, laboratoire et outillage fixes, qui imposent des commandes anticipées (hypothèses HP-11 et HP-20) |

Le séquencement des étapes et les seuils chiffrés de chaque point de décision sont décrits dans la [feuille de route](../01-cadrage/feuille-de-route.md).

---

## 3. Gouvernance

| Rôle | Responsabilités | Décisions |
|---|---|---|
| Conseil d'administration | Autorise l'investissement | D4 (go / no-go), déblocage du budget (jalon 5.12) |
| Sponsor (membre de la Direction générale) | Porte le projet devant le conseil, arbitre les écarts hors tolérance | D1, D2, D3, levée de leurs conditions (tâche 6.9), engagement de la commande de série (jalon 6.8), jalons « Prêt pour la production » et « Prêt à commercialiser » |
| Chef de projet | Planifie, coordonne, suit l'avancement, les coûts et les risques ; arbitre les fonctionnalités après la décision go / no-go | Décisions dans les tolérances (section 5) |
| Équipe projet | Réalise les tâches du Gantt et signale les écarts | Décisions techniques de son domaine |

Les profils de l'équipe sont décrits dans [profils et compétences](profils-et-competences.md).

Un point de décision défavorable entraîne un retour à une étape antérieure ou l'arrêt du projet, selon les règles de la feuille de route. Un point de décision peut être pris sous condition lorsque les données sont partielles (hypothèse HP-17) ; les conditions de D1 et D2 sont levées avant l'engagement de la commande de série (tâche 6.9, hypothèse HP-22).

---

## 4. Documents supports

| Domaine | Document | Contenu |
|---|---|---|
| Cadrage | [Document de cadrage](../01-cadrage/document-de-cadrage.md) | Problème, hypothèses, parties prenantes, périmètre |
| Cadrage | [Plan de recherche](../01-cadrage/plan-de-recherche.md) | Études de marché, utilisateurs et concurrence à mener |
| Cadrage | [Feuille de route](../01-cadrage/feuille-de-route.md) | Étapes, dépendances, seuils des décisions D1 à D4 |
| Cadrage | [Synthèse de recherche](../01-cadrage/synthese-recherche/synthese-de-recherche.md) | Résultats de la recherche documentaire, décision D1 |
| Délais | [Gantt](gantt.xlsx) | Tâches, dépendances, durées, charge, jalons, hypothèses de planning |
| Ressources humaines | [Profils et compétences](profils-et-competences.md) | Un persona par rôle : responsabilités, compétences, contribution |
| Ressources matérielles | [Liste des ressources](liste-des-ressources.md) | Effectifs, matériel, logiciels, prestations, délais d'obtention |
| Coûts | [Budget](budget.md) | Coûts par catégorie, ponctuels et récurrents, provision, échéances |
| Risques | [Registre des risques](registre-des-risques.md) | 7 risques majeurs : probabilité, impact, mitigation |
| Communication | [Communication interne](../03-communication/communication-interne.md) | Présentation du projet à l'équipe |
| Communication | [Communication exécutive](../03-communication/communication-executive.md) | Demande de budget au conseil d'administration |

Les documents sont interdépendants : un changement dans l'un est reporté dans ceux qu'il affecte (section 6).

---

## 5. Pilotage et contrôle

Le chef de projet suit le projet dans le cadre de la tâche 10.1 du Gantt.

| Objet suivi | Indicateur | Source |
|---|---|---|
| Délais | Avancement des tâches (% réalisé) et dates des jalons | Gantt |
| Coûts | Dépenses engagées comparées aux échéances budgétaires | Budget, section 9 |
| Risques | Nombre de risques critiques (score ≥ 15) et état de leurs mitigations | Registre des risques |
| Qualité | Conformité des livrables aux critères des points de décision ; revue qualité avant la décision go / no-go (tâche 5.10) | Feuille de route, Gantt |

**Tolérances.** Le chef de projet traite seul les écarts qui restent dans les tolérances ci-dessous ; au-delà, il les remonte au sponsor (principe de management par exception de PRINCE2).

| Tolérance | Seuil | Origine |
|---|---|---|
| Délai | Retard absorbable par la réserve de 10 jours ouvrés avant le jalon « Prêt à commercialiser » | Gantt, tâche 9.4 et hypothèse HP-16 |
| Coût | Dépassement couvert par la provision pour risques de 49 350 € | Budget, section 7 |
| Risque | Aucun nouveau risque critique (score ≥ 15) sans mitigation | Registre des risques |

**Revues.** Le registre des risques, le Gantt et le budget sont revus à chaque point de décision et lors des comités de pilotage (10.1).

---

## 6. Gestion des changements et traçabilité

- **Versions** : chaque document comporte un tableau de versions qui décrit l'objet de chaque modification ; le Gantt dispose d'un onglet « Versions ».
- **Dépôt Git** : chaque modification de document fait l'objet d'un commit dédié, avec un message en français qui nomme le document et l'objet du changement.
- **Décisions** : toute décision qui modifie le périmètre, le planning, le budget ou les ressources est décrite dans le tableau des versions de chaque document modifié, avec l'imprévu qui l'a causée.
- **Répercussion** : un changement de planning est reporté dans le budget et la liste des ressources ; un nouveau risque ou un risque modifié est reporté dans les documents indiqués par le registre.