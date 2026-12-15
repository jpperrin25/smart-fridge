# Plan de management de projet — Smart Fridge

**Version :** 1.0 — référentiel de pilotage aligné sur le Gantt V2.12 daté du 15/12/2026\
**Statut :** document de travail pour revue d’équipe et décision D4.\
**Projet pédagogique :** étude de cadrage, désirabilité, viabilité et faisabilité pour FroidNova Électroménager.

## 1. Objet et contexte

Smart Fridge évalue l’opportunité de lancer un réfrigérateur connecté à partir d’une plateforme existante. Le projet prépare une décision Go/No-Go éclairée; il ne constitue pas un engagement de fabriquer, certifier ou commercialiser un produit. Une preuve de concept restreinte sur un banc indépendant ESP32/DS18B20 est prévue pour examiner une chaîne de mesure, transmission, visualisation et alerte.

## 2. Objectifs et résultats attendus

- Définir le problème, les hypothèses, le périmètre et les exclusions.
- Préparer et documenter les études marché, concurrence et utilisateurs; distinguer un plan de recherche de résultats effectivement recueillis.
- Évaluer la viabilité économique et les capacités techniques, industrielles et de service.
- Préparer le registre des risques, le budget, les ressources, les communications et les critères d’acceptation.
- Présenter au Conseil une décision D4 argumentée, avec options, incertitudes, coûts et risques ouverts.

## 3. Périmètre et exclusions

Le périmètre documentaire est détaillé dans [`../01-cadrage/document-de-cadrage.md`](../01-cadrage/document-de-cadrage.md). Il inclut cadrage, recherche planifiée, idéation, étude de faisabilité, PMP et un banc d’essai pédagogique indépendant. La réalisation d’un produit industriel, l’intégration sur un réfrigérateur réel, le circuit froid, le compresseur, l’alimentation 230 V, une garantie de sécurité alimentaire, la certification et les engagements fournisseurs ne sont pas autorisés par la présente étude.

Les phases 6 à 9 du Gantt sont conditionnelles à une décision Go explicite au jalon 5.11 (D4). La date planifiée et fixée par HP-14 est le 18/12/2026; le calendrier ne vaut pas décision. La séquence des communications 5.8/5.9 et de la décision le même jour doit être confirmée.

## 4. Gouvernance et responsabilités

| Instance / rôle | Responsabilité | Limite |
|---|---|---|
| Conseil d’administration | Décision D4 et autorisation d’un scénario après présentation des preuves. | Le Gantt ou Codex ne peut pas prendre cette décision. |
| Sponsor | Arbitrages D1–D3, cadrage des critères de décision et préparation de D4. | Approbation et délégation nominative à confirmer. |
| Chef de projet | Planning, dépendances, coûts, risques, ressources, comptes rendus et cohérence documentaire. | Les noms ne sont pas affectés par le Gantt; confirmer les personnes. |
| Product manager | Besoin, périmètre, exigences et revue qualité WBS 5.10. | Seuils et arbitrages à faire valider. |
| Équipe fonctionnelle | Produire et relire les livrables selon ses compétences. | Les profils décrivent des rôles, pas des affectations confirmées. |
| Experts juridiques, cybersécurité, électrique, alimentaire et conformité | Avis spécialisés et qualification des obligations. | À mobiliser selon la configuration et le marché visés. |

Le détail des rôles et compétences figure dans [`profils-et-competences.md`](profils-et-competences.md); les effectifs et matériels dans [`liste-des-ressources.md`](liste-des-ressources.md).

## 5. Approche de gestion

Approche par phases avec points de décision, complétée par un suivi itératif des hypothèses et des risques. Le projet s’inspire des pratiques de planification, maîtrise des changements, gestion des risques, qualité et gouvernance de cadres tels que PMBOK/PRINCE2 sans revendiquer une certification. Les travaux avant D4 produisent les éléments nécessaires à la décision; les phases aval ne démarrent qu’après autorisation.

## 6. Planification, dépendances et jalons

Le classeur [`gantt.xlsx`](gantt.xlsx), version 2.12, est la représentation de planning : 10 phases, 54 tâches WBS, démarrage 26/10/2026, fin planifiée 17/12/2027. Les tickets Linear portent le suivi opérationnel et leurs échéances; le classeur reste la source de détail des dépendances et charges.

| Jalon | Date Gantt | Décideur prévu | Objet |
|---|---|---|---|
| 1.5 — Cadrage validé | 28/10/2026 | Sponsor | Approuver le problème et la méthode. |
| 2.5 — D1 désirabilité | 19/11/2026 | Sponsor | Évaluer les preuves de besoin. |
| 3.3 — D2 viabilité | 27/11/2026 | Sponsor | Examiner modèle, prix et coûts. |
| 4.6 — D3 faisabilité | 10/12/2026 | Sponsor | Examiner faisabilité technique/industrielle et conformité. |
| 5.11 — D4 Go/No-Go | 18/12/2026 | Conseil | Autoriser, refuser ou demander des compléments. |
| 8.5 — Prêt pour production | 22/10/2027 | Sponsor | Conditionnel après Go et preuves industrielles/certification. |
| 9.5 — Prêt à commercialiser | 17/12/2027 | Sponsor | Conditionnel après Go et validations applicables. |

Le Gantt indique des tâches 5.8, 5.9 et le jalon D4 au 18/12/2026. Leur ordre au sein de la journée n’est pas défini. HP-14 fixe la date de D4. Si le dossier exécutif ou la revue qualité n’est pas prêt avant séance, le Conseil statue sur un No-Go/compléments ou approuve formellement un changement de baseline avant de poursuivre; aucune approbation par défaut.

Les principaux enchaînements incluent recherche puis D1, idéation/modèle économique puis D2, études de faisabilité puis D3, livrables PMP et communications puis D4, puis seulement conception/développement conditionnels. L’équipe doit examiner les parallélismes et conflits de capacité à chaque mise à jour.

## 7. Ressources et compétences

Le Gantt et la liste des ressources prévoient 25 personnes réparties en 17 profils, dont neuf recrutements/contractualisations après Go. Ces chiffres sont des hypothèses de planification, pas des personnes confirmées. Les dates, disponibilité, capacité parallèle, licences en stock et matériel existant doivent être confirmés par les responsables concernés. Aucun recrutement ni achat n’est engagé par ce PMP.

## 8. Budget et contrôle des coûts

La charge du Gantt est de 1 417,64 j/h, dont 70,64 j/h pour les phases 1–5.10, 1 197 j/h pour les phases 6–9 conditionnelles, et 150 j/h de pilotage transversal. Le budget détaillé est dans [`budget.md`](budget.md). Les taux journaliers chargés, services cloud, coûts de certification, prix industriels et frais de support restent à confirmer par RH/Finance et des offres réelles. Les plaquettes fournisseurs sont fictives et non contractuelles. Aucune somme de ces supports ne vaut devis ou budget approuvé.

## 9. Gestion des fournisseurs et approvisionnements

La consultation WBS 4.2 sert à recueillir de vraies disponibilités, MOQ, délais, conditions, garanties, alternatives et prix datés. Les plaquettes sous `../04-references/Plaquettes_fictives/` sont des exemples pédagogiques; elles ne qualifient aucun fournisseur. Avant Go, aucun choix fournisseur ni achat n’est présumé. Après Go, achats et ingénierie documentent critères de sélection, dépendances, traçabilité, cycle de vie, pièces de rechange, risques de rupture et approbation de commande. Les tâches d’achat composants sont WBS 6.7 et 8.3.

## 10. Gestion des risques

Le registre [`registre-des-risques.md`](registre-des-risques.md) suit 18 risques R01–R18 par probabilité, impact, mesure, pilote fonctionnel, déclencheur, preuve et statut. Les scores initiaux sont qualitatifs; ils ne prédisent pas un coût. Un contrôle planifié ne réduit pas un risque tant que son efficacité n’est pas vérifiée. Aucune acceptation résiduelle n’est implicite.

R15 (capacité/durée/version de planning) est bloquant pour D4 jusqu’à rebaseline, vérification des disponibilités et accord humain. Le but opérationnel est zéro risque critique non traité ou accepté par défaut; le risque zéro absolu ne peut pas être démontré.

## 11. Gestion des exigences et qualité

Les exigences sont reliées au cadrage, aux tickets WBS/Linear, aux critères [`../06-validation/criteres-acceptation.md`](../06-validation/criteres-acceptation.md), au plan de test et aux preuves. Les critères distinguent acceptation du dossier, preuve de concept et exigences conditionnelles de produit. Une tâche ne passe à Done qu’après vérification et ajout de preuve; les jalons restent humains.

La revue qualité WBS 5.10 vérifie cohérence de version, chemins, liens, dates, responsabilités, charges, risques, budget, portée et critères avant D4.

## 12. Communication et décisions

- L’équipe suit les tâches, blocages et décisions opérationnelles dans Linear et les échanges internes selon [`../03-communication/communication-interne.md`](../03-communication/communication-interne.md).
- Le sponsor/Conseil reçoit une synthèse exécutive adaptée dans [`../03-communication/communication-executive.md`](../03-communication/communication-executive.md).
- Les décisions sont consignées dans [`../06-validation/journal-des-decisions.md`](../06-validation/journal-des-decisions.md), avec date, décideur, options, justification, impacts, preuve et état de validation.
- Aucune communication externe n’est réputée envoyée par la rédaction de ces modèles.

## 13. Gestion des changements, versions et documents

Toute modification de portée, date, charge, coût, fournisseur, architecture, exigence de données ou critère est proposée, évaluée (impact/risque/ressource), approuvée par la personne compétente, puis consignée dans le journal. Gantt, Linear et documents sont réconciliés ensuite. Les fichiers sources de l’énoncé et les plaquettes originales sont conservés; aucune copie contradictoire ne devient une nouvelle référence sans décision.

## 14. Suivi d’avancement et reporting

Le chef de projet met à jour l’avancement à partir de preuves, pas de la seule date planifiée. À chaque revue, rapporter : livrables terminés/vérifiés, écarts, charge restante, risques et actions, décisions requises, dépendances et changements. Consigner le compte rendu et les liens vers preuves dans les notes du pôle et Linear.

## 15. Préparation Go/No-Go

Le dossier D4 (date fixe HP-14) contient au minimum : résultats réellement observés et méthode, limites/biais, proposition de valeur, modèle économique et hypothèses, faisabilité, architecture et limites du banc, capacité/ressources, budget chiffré ou inconnues, risques résiduels, conformité à qualifier, options (Go, No-Go, compléments) et conséquences. Une recommandation n’est pas une décision. Les risques R07–R09/R13 exigent experts compétents avant engagement produit.

## 16. Références documentaires

- [Cadrage](../01-cadrage/document-de-cadrage.md), [plan de recherche](../01-cadrage/plan-de-recherche.md), [feuille de route](../01-cadrage/feuille-de-route.md).
- [Gantt](gantt.xlsx), [profils](profils-et-competences.md), [ressources](liste-des-ressources.md), [budget](budget.md), [risques](registre-des-risques.md).
- [Communication interne](../03-communication/communication-interne.md), [communication exécutive](../03-communication/communication-executive.md).
- [Prototype](../05-prototype/perimetre-prototype.md), [architecture](../05-prototype/architecture.md), [matériel](../05-prototype/materiel.md), [tests](../05-prototype/plan-de-test.md).
- [Critères](../06-validation/criteres-acceptation.md), [décisions](../06-validation/journal-des-decisions.md), [revue finale](../06-validation/revue-finale.md).
