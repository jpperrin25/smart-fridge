# Suivi des livrables — Smart Fridge

**Référence planning :** Gantt V2.12 daté du 15/12/2026. **Statut général :** en revue; aucun jalon Go/No-Go n’est déclaré terminé par ce suivi.

Légende : **Présent** = fichier non vide observé; **Partiel** = contenu à vérifier ou à compléter; **À confirmer** = décision, preuve ou source manquante; **Conditionnel** = seulement après Go.

| WBS | Livrable | Fichier | État documentaire / action |
|---|---|---|---|
| 1.2 | Cadrage | `01-cadrage/document-de-cadrage.md` | Présent; hypothèses et exclusions à revoir avec l’équipe. |
| 1.3 | Plan de recherche | `01-cadrage/plan-de-recherche.md` | Présent; plan de méthode, pas des résultats. |
| 1.4 | Feuille de route | `01-cadrage/feuille-de-route.md` | Présent; vérifier correspondance aux WBS 2–4 et jalons. |
| 5.2 | Gantt | `02-plan-de-management/gantt.xlsx` | Version 2.12; conserver les formules et vérifier le séquencement D4. |
| 5.3 | Profils et compétences | `02-plan-de-management/profils-et-competences.md` | Présent; fonctions prévues, affectations/capacité à confirmer; liens à harmoniser. |
| 5.4 | Liste des ressources | `02-plan-de-management/liste-des-ressources.md` | Présent; quantités, stocks et délais à vérifier par les responsables. |
| 5.5 | Registre des risques | `02-plan-de-management/registre-des-risques.md` | Proposition R01–R18; contrôle/preuve et statut à tenir à jour; aucun risque clos sans preuve. |
| 5.6 | Budget | `02-plan-de-management/budget.md` | Estimation structurée; taux et devis réels à obtenir; aucun budget approuvé. |
| 5.7 | PMP maître | `02-plan-de-management/pmp-maitre.md` | Document maître proposé; revue d’équipe requise. |
| 5.8 | Communication interne | `03-communication/communication-interne.md` | Support préparé, non envoyé. |
| 5.9 | Communication exécutive | `03-communication/communication-executive.md` | Support préparé, non envoyé; budget et résultats à compléter avant D4. |
| 5.10 | Revue qualité et critères | `06-validation/criteres-acceptation.md` | Critères proposés; seuils/tests à confirmer, aucun test déclaré réussi. |
| 5.11 | D4 — Go/No-Go | `06-validation/journal-des-decisions.md` | Décision humaine planifiée le 18/12/2026; approbation non présumée. |
| 4.1 | Banc d’essai | `05-prototype/` | Périmètre, architecture, matériel, test plan; essais non exécutés/à confirmer. |
| 7.1–7.6 | Firmware, backend, app, prototypes et essais | tickets Linear | Conditionnels après D4; aucun travail aval n’est autorisé par le présent document. |
| 8.1–9.5 | Conformité, industrialisation, commercialisation | tickets Linear | Conditionnels après Go; devis et avis experts requis. |
| 10.1 | Pilotage et risques | Linear, Gantt, notes | Continu; mise à jour à chaque revue et changement approuvé. |

## Points bloquants / décisions

- Confirmer capacité, disponibilité et responsables nominatifs; traiter R15.
- Confirmer ordre des livrables 5.8/5.9 et de D4 le 18/12/2026; appliquer HP-14 : No-Go/compléments à la date fixe ou changement de baseline approuvé formellement.
- Obtenir tarifs RH/Finance, fournisseurs et prestations externes avant budget ferme.
- Confirmer transport HTTP/MQTT et disponibilité du code prototype avant exécution des essais.
- Vérifier les liens Markdown après intégration dans le dépôt et l’état des deux remotes.
