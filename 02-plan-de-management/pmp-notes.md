# PMP — Notes de travail

> Mémoire évolutive du pilotage du projet.

## État actuel
- Statut : projet et 54 tâches Gantt suivis dans Linear; complétude documentaire en revue. Les remotes en cache concordent au commit a0fd032; les têtes distantes en direct restent à vérifier.
- Dernière mise à jour : 2026-12-15.

## Décisions de pilotage
- Linear est la source de vérité des tâches et statuts ; le Gantt Excel reste la vue du planning.
- Une tâche passe à `In Progress` lorsque le travail substantiel commence ; elle passe à `Done` après vérification des critères d’acceptation et ajout d’une preuve.
- Les jalons Go/No-Go et les tâches « À réaliser si GO » restent soumis à validation humaine.
- Codex crée un commit local ciblé à la fin d’une unité cohérente, après revue ; aucun push automatique.

## Planning et jalons
- Baseline Gantt V2.12 : 26/10/2026–17/12/2027; D4 fixé par HP-14 au 18/12/2026.
- Le classeur comprend 54 tâches WBS, dix phases, les hypothèses HP-01 à HP-16 et les feuilles Gantt/Hypothèses/Versions.
- Charge totale planifiée calculée : 1 417,64 j/h; disponibilité, capacité et affectations restent à confirmer. Phases 6–9 conditionnelles à Go explicite.

## Ressources et compétences
- Équipe Linear : Jeanperrin25.
- Responsable individuel et approbateur secondaire : à confirmer.

## Budget et hypothèses financières
- Aucun budget validé dans cette mise à jour.

## Risques et mesures de mitigation
- Risque : tâche clôturée sans preuve. Mitigation : vérifier les critères avant `Done`.
- Risque : doublons Linear. Mitigation : rechercher avant création.
- Risque : commit de changements hors sujet ou secrets. Mitigation : contrôler `git status` et le diff avant chaque commit.
- Blocage restant : la création des Linear Loops de fond doit être faite dans l’interface Linear ; l’interface ouverte dans cette session était déconnectée.

## Historique des travaux

### 2026-11-09 — Initialisation Linear et du cycle de travail
- Travail réalisé : création du projet `Smart Fridge` (P-JEA-1) avec dates et lien Notion ; création de JEA-5, passée à `In Progress` ; règles locales ajoutées aux consignes du dépôt ; Gantt adapté placé dans le dossier PMP.
- Résultat : le projet et le suivi d’une première tâche sont en place. Au 09/11, le Loop de fond restait à configurer et les tâches Gantt n’étaient pas importées; cette situation historique a été remplacée par l’alignement de 54 tickets le 15/12.
- Documents concernés : `AGENTS.md`, `gantt.xlsx`, les trois fichiers de notes des pôles.
- Références : [Projet P-JEA-1](https://linear.app/jeanperrin25/project/smart-fridge-d4abf4d269f8), [JEA-5](https://linear.app/jeanperrin25/issue/JEA-5/configurer-le-flux-de-travail-smart-fridge-entre-linear-notion-et-git), [Architecture Notion](https://app.notion.com/p/4137c14284a181b791d0d2dfe6bff9a8?pvs=204), [dépôt GitHub](https://github.com/EpitechMscProPromo2029/T-CEN-500-REN-5-1-smartFridgef-2).

## Actions et tâches Linear
- [ ] Configurer et vérifier le Linear Loop de fond ; raccorder le dépôt GitHub au projet.
  - Critères d’acceptation : le Loop traite uniquement le projet Smart Fridge, conserve les gates humaines et documente ses preuves ; le projet Linear référence le dépôt exact.
  - Référence Linear : JEA-5.

## Prochaine étape
Ouvrir une session Linear connectée et finaliser la configuration du Loop ; vérifier ensuite le lien GitHub dans le projet Linear.

## 2026-11-09 — Consolidation documentaire et prototype
- Architecture documentaire cible : cadrage, PMP, communication, références,
  prototype et validation dans six dossiers distincts.
- Le hook `.githooks/post-commit` pousse la branche courante vers `origin`
  et `school`, après vérification des URL ; aucun force push.
- Le double push est autorisé par l'utilisateur pour ces deux dépôts précis.
- Prototype indépendant : charge estimée à 40 h (DEV-01 20 h, DEV-02 12 h,
  OPS-01 8 h), réserve indicative de 6 à 8 h.
- Les estimations globales du Gantt restent à auditer.
- Capacité déclarée : 4 h/personne/semaine en régime habituel ; 10 h
  exceptionnellement comme plafond, pas comme charge normale.
- Échéance projet : 20/12/2026.
- Incohérence corrigée : le hook effectue bien un double push automatique
  après commit ; les pushes restent sans force.


### 2026-12-15 — Alignement sur le Gantt v2.12 et revue PMP
- Travail réalisé : les 54 tickets Gantt de Linear ont été alignés sur les titres, dates de fin, descriptions et dépendances du classeur joint; 11 fiches de parties prenantes PA-01 à PA-11 et le ticket plan PA-00 laissés inchangés.
- Résultat : le jalon D4 est au 18/12/2026; les phases 6–9 restent conditionnelles. R15 demeure bloquant jusqu’à rebaseline/capacité et accord humain.
- Livrables concernés : PMP maître, registre, budget, critères, communications, prototype et revue finale. Les propositions attendent revue humaine; aucun résultat de recherche ou de test n’est présumé.
- Décision : le Gantt 2.12 est la baseline documentaire demandée; les pointeurs locaux `origin/main` et `school/main` concordent à a0fd032; un fetch direct des têtes distantes reste requis avant de déclarer la synchronisation serveur vérifiée.
