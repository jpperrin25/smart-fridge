# Communication interne - Équipe projet Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 16-12-2026 | Version initiale |
| 1.1     | 17-12-2026 | Sponsor rattaché à la Direction générale |

| | |
|---|---|
| **Émetteur** | Chef de projet |
| **Destinataires** | Équipe projet Smart Fridge |
| **Date de diffusion** | 18/12/2026 (tâche 5.8 du Gantt) |
| **Objet** | Présentation du projet : objectifs, organisation et fonctionnement |

---

## 1. Le projet en bref

L'entreprise étudie le lancement d'un réfrigérateur connecté qui suit le contenu, les quantités et les dates limites des produits, alerte avant qu'un produit ne se perde et propose des repas à partir du stock. L'objectif est de réduire le gaspillage alimentaire à domicile et de créer un nouveau relais de croissance face à la baisse des marges sur les réfrigérateurs traditionnels.

Le produit repose sur une plateforme frigorifique existante : l'équipe conçoit uniquement les modules connectés (électronique, capteurs, application mobile et cloud).

**Où en est le projet.** Le cadrage est terminé. La désirabilité a été validée sous condition, sur la base de la recherche documentaire ; la recherche auprès des foyers reste à mener. Le conseil d'administration rend sa décision go / no-go le 18/12/2026.

---

## 2. Les étapes du projet

| Phase | Période | Résultat attendu |
|---|---|---|
| 1 à 5. Cadrage, recherche, idéation, faisabilité, plan de management | 26/10 → 18/12/2026 | Décision go / no-go du conseil |
| 6. Conception détaillée | 21/12/2026 → 09/04/2027 | Architecture, design de l'application, nomenclature, équipe constituée |
| 7. Développement | 17/02 → 24/09/2027 | Firmware, cloud, application, 20 prototypes testés, bêta auprès de 10 foyers |
| 8. Certification et industrialisation | 15/03 → 22/10/2027 | Marquage CE, ligne adaptée, présérie de 100 unités |
| 9. Préparation de la commercialisation | 27/09 → 17/12/2027 | Série initiale de 1 000 unités, service après-vente formé, stratégie de lancement |

**Jalons à retenir** : déblocage du budget (18/12/2026), engagement de la commande de série (12/03/2027), prêt pour la production (22/10/2027), prêt à commercialiser (17/12/2027).

Le détail des tâches, des responsables et des dépendances se trouve dans le [Gantt](../02-plan-de-management/gantt.xlsx).

---

## 3. Organisation

| Rôle | Ce qu'il fait pour l'équipe |
|---|---|
| Conseil d'administration | Autorise l'investissement et débloque le budget |
| Sponsor, membre de la Direction générale | Arbitre les écarts importants et valide les jalons majeurs |
| Chef de projet | Coordonne l'équipe, suit l'avancement, les coûts et les risques ; arbitre les fonctionnalités à partir du développement |
| Membres de l'équipe | Réalisent les tâches qui leur sont confiées et signalent les écarts au plus tôt |

L'équipe compte 25 personnes sur la durée du projet. Les 16 profils internes interviennent selon les phases ; 9 personnes (développeurs embarqué, backend et mobile, ingénieurs QA) rejoignent le projet après la décision go / no-go, à partir de février 2027. Chaque rôle est décrit dans [profils et compétences](../02-plan-de-management/profils-et-competences.md).

---

## 4. Méthode de travail

- **Des étapes avec des points de décision.** Jusqu'à la décision go / no-go, chaque étape se termine par une décision (désirabilité, viabilité, faisabilité, go / no-go) fondée sur des seuils fixés à l'avance dans la [feuille de route](../01-cadrage/feuille-de-route.md). L'étape suivante ne démarre qu'après cette décision.
- **Des sprints pour le logiciel.** Le firmware, le cloud et l'application sont développés en parallèle, en sprints de deux semaines.
- **Une planification ferme pour le matériel.** Les commandes de composants, la certification et l'outillage ont des délais longs : leurs dates sont fixées à l'avance et ne bougent qu'avec l'accord du sponsor.

---

## 5. Règles de fonctionnement

1. **Avancement** : chaque responsable met à jour le pourcentage réalisé de ses tâches dans le Gantt avant chaque comité de pilotage.
2. **Écarts** : tout retard ou surcoût est signalé au chef de projet dès qu'il est connu. Le chef de projet traite les écarts couverts par la réserve de planning de 10 jours et par la provision pour risques ; au-delà, il les remonte au sponsor.
3. **Risques** : tout nouveau risque est signalé au chef de projet, qui l'évalue dans le [registre des risques](../02-plan-de-management/registre-des-risques.md).
4. **Documents** : toute modification d'un document est décrite dans son tableau des versions et fait l'objet d'un commit dédié, avec un message en français.

---

## 6. Points d'attention

| Risque | Ce qui est attendu de l'équipe |
|---|---|
| Délais de livraison des composants (26 semaines ou plus) | Valider la nomenclature à temps (6.4) pour engager la commande le 12/03/2027 |
| Fiabilité de l'inventaire | Mesurer le taux d'identification des produits dès la preuve de concept et prévoir la correction manuelle dans l'application |
| Certification et cybersécurité | Intégrer les exigences de sécurité dès l'architecture ; l'audit de sécurité (7.7) précède la certification |
| Recrutement | Préparer l'accueil des recrues pour un démarrage du développement le 17/02/2027 |

---

## 7. Documents de référence

- [Plan de management de projet](../02-plan-de-management/pmp-maitre.md) : organisation, gouvernance et pilotage
- [Gantt](../02-plan-de-management/gantt.xlsx) : planning, responsables et jalons
- [Feuille de route](../01-cadrage/feuille-de-route.md) : étapes et critères de décision
- [Registre des risques](../02-plan-de-management/registre-des-risques.md) : risques et mitigations
- [Liste des ressources](../02-plan-de-management/liste-des-ressources.md) : matériel, logiciels et prestations