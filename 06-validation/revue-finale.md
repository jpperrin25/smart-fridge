# Revue finale — Smart Fridge

**État de revue :** revue documentaire préparatoire, non signée.\
**Baseline consultée :** commit local `a0fd032` (`docs: add Smart Fridge reference brochures`), Gantt `02-plan-de-management/gantt.xlsx`, version 2.12, D4 prévu le 18/12/2026.\
**Décision Go/No-Go :** non prise par cette revue.

## Synthèse

Le dépôt local consulté est sur `main`; le cache Git indique `HEAD`, `origin/main` et `school/main` sur `a0fd032`. L’état de travail présente un ZIP d’intégration non suivi; les plaquettes HTML/CSV sont présentes sous `04-references/Plaquettes_fictives/`. Un `git fetch` en direct n’a pas été effectué dans cette revue; ces pointeurs ne prouvent pas à eux seuls que les serveurs distants n’ont pas avancé.

Le commit de traduction `7a56317` montre des renommages à 100 %; les anciens contenus des sept livrables visés étaient vides dans leur historique parent. Les destinations françaises étaient donc aussi vides. Les propositions de ce paquet complètent ces livrables, mais nécessitent une revue d’équipe et une application dans le vrai dépôt.

| Livrable | WBS | État | Contrôle / preuve disponible | Écart / action |
|---|---:|---|---|---|
| Cadrage | 1.2 | Partiellement conforme | Document complet avec hypothèses et exclusions. | Confirmer cohérence finale et liens. |
| Plan de recherche | 1.3, 2.x | Partiellement conforme | Méthodes et livrables planifiés. | Aucun résultat d’étude ajouté; joindre résultats seulement après réalisation. |
| Feuille de route | 1.4 | Partiellement conforme | Enchaînement haut niveau décrit. | Réconcilier dates/dépendances avec Gantt 2.12. |
| Gantt | 5.2 | Conforme à la version observée | Workbook possède feuilles Gantt, Hypothèses, Versions; version 2.12; nouvelles tâches 5.10, 6.6, 6.7, 8.3, 9.4. | Vérifier les formules dans LibreOffice et confirmer l’ordre intrajournalier 5.8/5.9/D4. |
| Profils | 5.3 | Partiellement conforme | 17 profils fonctionnels, 25 personnes selon document. | Corriger références aux anciens chemins/noms; confirmer capacités et affectations. |
| Ressources | 5.4 | Partiellement conforme | Quantités, délais, tâche d’obtention et hypothèses présentes. | Corriger chemins; vérifier stock, quantités et hypothèses auprès des responsables. |
| Registre risques | 5.5 | À relire | Proposition couvre R01–R18, mitigations et preuves. | Aucun contrôle vérifié; valider propriétaires fonctionnels et actions. R15 bloque D4. |
| Budget | 5.6 | À confirmer | Proposition sépare charges et postes à chiffrer. | RH/Finance et achats doivent fournir coûts réels; aucune enveloppe approuvée. |
| PMP maître | 5.7 | À relire | Document central proposé et lié aux livrables. | Revue du sponsor et de l’équipe nécessaire. |
| Communication interne/exécutive | 5.8/5.9 | À relire | Supports préparés, non envoyés. | Valider dates, destinataires et chiffres; séquencer avant D4. |
| Critères d’acceptation | 5.10 | À confirmer | Trois niveaux et critères du banc précisés. | Confirmer seuils uniquement avec preuves/experts; aucun test déclaré réussi. |
| Prototype | 4.1; 7.x conditionnel | Partiellement conforme | Périmètre, matériel, architecture et plan de test existent. | Pas de code exécutable observé; HTTP/MQTT ouvert; essais non exécutés. |
| Plaquettes fictives | 4.2, 5.4–5.6 | Partiellement conforme | Quatre artefacts sous `04-references/Plaquettes_fictives/`. | Afficher les mentions fictives et ne pas les présenter comme devis. |
| Journal décisions | 5.11 | À confirmer | Deux entrées de planning/tolérance proposées. | Validation des décideurs et procès-verbal D4 manquants; éviter un faux statut approuvé. |
| Dépôt Git / sync | — | À confirmer | `main`, `a0fd032`, pointeurs `origin/main`/`school/main` égaux dans cache local. | Accès réseau live non vérifié; ZIP `kit-smart-fridge-integration(1).zip` reste non suivi. Ne pas supprimer sans instruction. |

## Contrôles effectués

- `git status --short --branch`: `main...origin/main`, avec `kit-smart-fridge-integration(1).zip` non suivi.
- `git remote -v`: `origin` personnel et `school` Epitech avec URL attendues.
- `git log -5 --oneline`: dernier commit local `a0fd032`; branches locales de suivi school/origin alignées sur ce commit.
- Workbook xlsx inspecté via ses fichiers XML et l’extraction de données : version 2.12; feuilles Gantt, Hypothèses, Versions; fin 17/12/2027; D4 18/12/2026.
- Les destinations de renommage étudiées étaient vides dans le parent du commit `7a56317`; les renommages Git à 100 % ne démontrent pas un déplacement de contenu métier.
- Aucun code source exécutable de prototype n’a été trouvé dans l’arborescence affichée; les tests matériels ne sont donc pas exécutables dans cette revue.

## Décisions humaines / risques ouverts

1. Confirmer que le commit `a0fd032` est la dernière version de l’école et du dépôt personnel par vérification réseau.
2. Revoir la capacité réelle, responsabilités nominatives et charges. 1 417,64 j/h est une charge Gantt, pas une capacité validée.
3. Clarifier la séquence 5.8/5.9/D4 sur le 18/12/2026; si le dossier n’est pas prêt, appliquer HP-14 : décision No-Go/compléments à la date fixe ou changement de baseline formel approuvé.
4. Faire valider les entrées D-2026-12-15-01 et D-2026-12-15-02; elles ne sont pas déclarées approuvées par défaut.
5. Obtenir devis réels, coûts chargés et avis de spécialistes avant engagement.
6. Décider HTTP/MQTT et confirmer l’existence/attente du code prototype.
7. Conserver R01–R18 ouverts jusqu’à preuves; faire approuver séparément toute acceptation de risque résiduel.

## État de préparation

- **Soutenance documentaire :** partielle; livrables vides ont maintenant des propositions à relire, liens, chiffres réels et décisions manquent.
- **D4 :** pas prêt à être déclaré prêt. Le budget, les preuves de recherche/faisabilité, la revue de capacité, le séquencement et les approbations sont à confirmer.
- **Phases 6–9 :** conditionnelles; aucune exécution autorisée par cette revue.

## Validation humaine

| Relecteur / rôle | Décision | Date | Commentaires / preuve |
|---|---|---|---|
| Chef de projet | À signer | | |
| Sponsor | À signer | | |
| Conseil d’administration (D4) | À décider | | |
