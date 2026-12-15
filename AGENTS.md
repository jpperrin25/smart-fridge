# AGENTS.md — SMART FRIDGE

## 1. Mission

Smart Fridge est une étude pédagogique de cadrage, de faisabilité et de
viabilité destinée à préparer une décision Go/No-Go pour FroidNova
Électroménager.

Le projet ne consiste pas à fabriquer un réfrigérateur réel.
Le banc d'essai technique est une expérimentation indépendante et limitée.

## 2. Architecture documentaire

- `01-cadrage/` : cadrage, recherche et feuille de route.
- `02-plan-de-management/` : pilotage, Gantt, ressources, budget et risques.
- `03-communication/` : communication interne et exécutive.
- `04-references/` : documents sources et références.
- `05-prototype/` : documentation du banc d'essai technique.
- `06-validation/` : critères, revue finale et journal de décisions.

Le classeur de planning de référence est `02-plan-de-management/gantt.xlsx` (version 2.12 au 15/12/2026); D4 est planifié le 18/12/2026 et n’est jamais automatique.

Les documents transverses à la racine sont :
- `README.md`
- `Plan-de-travail.md`
- `Suivi-des-livrables.md`
- `AGENTS.md`

Les notes de travail des pôles sont conservées dans leur dossier respectif.

## 3. Sources de vérité

- Notion : spécifications, décisions et contexte durable.
- Linear : tâches, responsables, statuts et échéances.
- Gantt Excel : représentation du planning et des dépendances.
- Git : fichiers, versions et historique documentaire.

Ne pas recopier intégralement une source dans une autre.
Mettre des liens et références lorsque c'est utile.

## 4. Notes de travail

Après un travail significatif, une décision ou un blocage, compléter les
notes du pôle concerné.

Chaque entrée précise si possible :
- Date et contexte
- Travail réalisé
- Décisions validées
- Hypothèses et incertitudes
- Questions ouvertes
- Actions et livrables concernés
- Références utiles

Préserver l'historique. Ne pas enregistrer de secrets ou tokens.

## 5. Linear et tâches

Linear est la source de vérité des tâches et de leurs statuts.
Rechercher les tâches existantes avant toute création.
Ne jamais inventer responsable, échéance ou validation.

Une tâche passe à `In Progress` au début du travail substantiel.
Elle passe à `Done` uniquement après vérification des critères
d'acceptation et ajout d'une preuve.

Ne pas créer ou clôturer des tâches en masse sans validation humaine.

## 6. Périmètre et décisions

Distinguer explicitement :
- Fait confirmé
- Hypothèse
- Proposition
- Estimation
- Décision validée
- Question ouverte

Les décisions Go/No-Go et les tâches conditionnelles à un Go nécessitent
une validation humaine.

Le prototype indépendant ne constitue pas une autorisation de construire
le réfrigérateur connecté. Les phases 6–9 du Gantt sont conditionnelles à
un Go explicite au jalon 5.11.

## 7. Prototype technique

Périmètre de référence :
- ESP32 DevKit
- DS18B20
- Résistance 4,7 kΩ
- Breadboard, câbles et alimentation USB basse tension
- LED ou buzzer recommandé

Objectif : démontrer mesure réelle, transmission, visualisation et alerte.

Hors périmètre :
- Installation dans un vrai réfrigérateur
- Contrôle du compresseur ou du circuit frigorifique
- Secteur 230 V
- Validation de la conservation ou de l'innocuité alimentaire
- Industrialisation

HTTP ou MQTT reste à arbitrer.
Les données simulées doivent toujours être identifiées comme telles.

## 8. Git et double push

La branche principale est `main`.
Faire des commits atomiques, explicites et cohérents.

Avant chaque commit :
1. Examiner `git status`.
2. Examiner le diff.
3. Vérifier les fichiers ajoutés et les secrets.
4. Exécuter les contrôles pertinents.
5. Vérifier la cohérence documentaire.

Le hook versionné `.githooks/post-commit` pousse automatiquement la
branche courante vers :
- `origin` : `git@github.com:jpperrin25/smart-fridge.git`
- `school` : `git@github.com:EpitechMscProPromo2029/T-CEN-500-REN-5-1-smartFridgef-2.git`

Le hook vérifie les URL exactes et n'utilise jamais `--force`.
Si un push échoue, le commit reste local : signaler l'erreur et résoudre
la divergence sans force push.

L'autorisation de double push ne couvre pas la fusion de pull requests,
la modification des protections de branche ou un troisième dépôt.
Ne jamais fusionner une PR dans `main` sans validation humaine.

## 9. Qualité documentaire

Préserver les documents existants et leur historique.
Éviter les doublons.
Ne pas présenter une recherche planifiée comme déjà réalisée.
Ne pas transformer une estimation en mesure réelle.
Signaler les contradictions entre les livrables.

## 10. Fin de travail

À la fin d'une unité cohérente :
- Résumer les changements.
- Mettre à jour les notes concernées.
- Vérifier les livrables.
- Examiner le diff et les statuts Git.
- Créer un commit local si les contrôles sont satisfaisants.
- Vérifier les deux pushes et leurs références.

Ne jamais déclarer une opération réussie sans preuve.
