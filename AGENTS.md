# AGENTS.md — Smart Fridge

## 1. Mission du projet

Smart Fridge vise à évaluer et structurer le lancement d'un réfrigérateur connecté afin de permettre à une entreprise d'électroménager de prendre une décision Go/No-Go.

Le projet porte sur l'étude, la faisabilité et la viabilité de l'initiative.
Il ne vise pas la construction du produit.

Les documents de référence sont :
- Plan-de-travail.md
- Suivi-des-livrables.md

Ils doivent être respectés et conservés.

## 2. Organisation des pôles

### 01 — Framing

Dossier : 01-framing/

Responsabilités :
- project-framing.md : cadrage du projet
- research-plan.md : plan des analyses à conduire
- roadmap.md : roadmap de haut niveau
- framing-notes.md : mémoire de travail du pôle

### 02 — PMP

Dossier : 02-pmp/

Responsabilités :
- pmp-master.md : pilotage et gouvernance
- gantt.xlsx : planning et dépendances
- profiles-and-skills.md : profils et compétences
- resource-list.md : ressources matérielles
- budget.md : estimation des coûts
- risk-register.md : registre des risques
- pmp-notes.md : mémoire de travail du pôle

### 03 — Communication

Dossier : 03-communication/

Responsabilités :
- internal-communication.md : communication à l'équipe projet
- executive-communication.md : communication destinée au board
- communication-notes.md : mémoire de travail du pôle

## 3. Gestion des notes automatiques

Chaque pôle possède son propre fichier de notes.

Mettre à jour les notes après un travail significatif, une décision,
une validation, un changement de périmètre ou l'identification d'un blocage.

Chaque entrée doit préciser si possible :
- Date
- Contexte
- Travail réalisé
- Décisions prises
- Hypothèses et incertitudes
- Questions ouvertes
- Actions à réaliser
- Livrables concernés
- Références GitHub et Linear

Ne pas recopier les conversations.
Ne pas enregistrer de secrets, mots de passe ou tokens.
Ne pas transformer une hypothèse en décision validée.
Préserver l'historique des notes précédentes.

## 4. Gestion des tâches et Linear

Linear sera utilisé comme source de vérité pour les tâches,
leurs responsables, priorités, statuts et échéances.

Chaque tâche devra comporter autant que possible :
- Un titre explicite
- Une description contextualisée
- Un pôle : framing, pmp ou communication
- Un livrable concerné
- Des critères d'acceptation
- Les dépendances éventuelles
- Une priorité et une échéance si elles sont connues

Avant toute création, rechercher les tâches existantes
pour éviter les doublons.

Ne jamais inventer un responsable, une échéance ou une validation.
Ne pas prétendre qu'une tâche a été créée sans confirmation de Linear.

Au début d'un travail substantiel, rechercher l'issue correspondante et la passer à `In Progress` si elle existe. À la fin, enregistrer le résultat et sa preuve ; passer à `Done` uniquement après vérification des critères d'acceptation. En cas de blocage, documenter le blocage et laisser la tâche ouverte. Créer une tâche lorsqu'une action concrète est décidée, après recherche de doublons ; ne pas créer ou clôturer des tâches en masse sans validation humaine.

Lorsque l'intégration Linear est disponible et autorisée,
suivre les permissions et règles de validation convenues.
Préparer les propositions si l'accès ou l'autorisation manque.

## 5. Git et commits fréquents

Le dépôt utilise GitHub avec main comme branche principale.

Faire des commits fréquents, atomiques et compréhensibles.

Un commit doit correspondre à une évolution cohérente :
- Livrable terminé ou amélioré
- Mise à jour documentaire significative
- Correction
- Mise à jour du planning ou des risques
- Évolution de configuration

Avant chaque commit :
1. Examiner git status.
2. Examiner le diff.
3. Vérifier qu'aucun secret ou fichier temporaire n'est ajouté.
4. Exécuter les contrôles pertinents.
5. Vérifier que les notes de pôle sont cohérentes.
6. Utiliser un message de commit explicite.

Après ces contrôles, Codex Agent crée automatiquement un commit local pour chaque unité de travail cohérente, sans demander une confirmation supplémentaire pour le commit local. Cette autorisation ne couvre aucun push, merge, publication ou déploiement. Ne jamais inclure des modifications sans rapport dans un commit.

Ne jamais effectuer de push sans validation humaine explicite.
Ne jamais fusionner dans main sans validation humaine.

Conventions de messages :
- docs: mise à jour documentaire
- feat: ajout d'un livrable ou contenu
- fix: correction
- chore: maintenance du dépôt
- plan: mise à jour du planning ou du pilotage

## 6. GitHub Actions

Les automatisations peuvent contrôler :
- La présence des livrables attendus
- La cohérence de l'arborescence
- La qualité des fichiers Markdown
- Les liens internes
- Les conventions documentaires
- Les tests et contrôles disponibles

Les automatisations ne doivent jamais contourner
les protections de branches ou les validations humaines.

## 7. Règles de collaboration

Toujours distinguer :
- Faits confirmés
- Hypothèses
- Propositions
- Décisions validées
- Questions ouvertes

Ne pas inventer de contenu, de données, de prix,
de résultats de recherche ou de validation.

Préserver les documents existants.
Éviter les doublons.
Privilégier les modifications minimales et traçables.

Signaler les incohérences entre les livrables
et proposer les corrections nécessaires.

## 8. Fin de session ou de travail significatif

À la fin d'une étape :
1. Résumer les changements réalisés.
2. Mettre à jour les notes du pôle concerné.
3. Identifier les tâches Linear à créer ou actualiser.
4. Vérifier les livrables concernés.
5. Contrôler git status et le diff.
6. Créer automatiquement un commit local si les contrôles sont satisfaisants
   et si les changements forment une unité cohérente ; sinon, expliquer le blocage.
7. Présenter les éventuelles validations humaines requises.

Ne jamais déclarer une opération réussie sans l'avoir vérifiée.
