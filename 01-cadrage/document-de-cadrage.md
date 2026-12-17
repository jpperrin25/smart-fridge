# Document de cadrage - Smart Fridge

| Version | Date       | Objet              |
|---------|------------|--------------------|
| 1.0     | 27-10-2026 | Version initiale   |
| 1.1     | 29-11-2026 | Définition des éléments hors périmètres  |
| 1.2     | 15-12-2026 | Banc d'essai ajouté au périmètre comme preuve de concept |
| 1.3     | 17-12-2026 | Preuve de concept ramenée à la définition de la démarche de validation technique ; réalisation des études et de la preuve de concept placée hors périmètre ; renvoi vers le Gantt et le PMP pour la stratégie de production et de livraison |

Ce document sert de référence commune à toutes les parties prenantes. Il synthétise l'espace du problème, les hypothèses initiales, le périmètre du projet et ce qui en est explicitement exclu. Il décrit une démarche, pas des résultats : aucune hypothèse n'y est considérée comme validée.

---

## 1. Contexte

Une entreprise d'électroménager de taille intermédiaire voit ses marges se réduire sur le réfrigérateur traditionnel. Ce produit continue de se vendre, mais la concurrence est forte et l'innovation ralentit.

En parallèle, la maison devient de plus en plus connectée : thermostats, éclairage, assistants vocaux, serrures, aspirateurs robots… Ces objets automatisent le confort, l'énergie, l'hygiène ou la sécurité, et collectent des données pour améliorer l'expérience utilisateur.

Le conseil d'administration considère le réfrigérateur connecté comme un levier de croissance possible. Avant d'engager plusieurs millions d'euros, il a besoin d'éléments pour prendre une décision **go / no-go** éclairée.

---

## 2. Espace du problème

### 2.1 Énoncé du problème

L'entreprise doit retrouver un levier de croissance sur son marché historique. Elle ne sait pas encore si un réfrigérateur connecté répond à un besoin réel, s'il est rentable et si elle a la capacité de le produire et de le distribuer.

Elle n'a pas non plus de démarche établie pour initier ce type de projet.

### 2.2 Questions à résoudre avant toute décision

| Axe          | Question centrale                                                      |
|--------------|------------------------------------------------------------------------|
| Désirabilité | Existe-t-il un besoin utilisateur réel pour un réfrigérateur connecté ? |
| Viabilité    | Le projet a-t-il du sens économiquement pour l'entreprise ?            |
| Faisabilité  | Le projet est-il réalisable sur les plans technique et opérationnel ?  |

### 2.3 Parties prenantes

| Partie prenante             | Rôle vis-à-vis du projet                                   | Attente principale                              |
|-----------------------------|------------------------------------------------------------|-------------------------------------------------|
| Conseil d'administration    | Décideur, sponsor financier                                | Éléments fiables pour décider go / no-go        |
| Direction générale          | Arbitrage stratégique, allocation des ressources           | Alignement avec la stratégie de l'entreprise    |
| Équipe projet               | Cadrage, planification, pilotage                           | Objectifs, périmètre et méthode clairs          |
| R&D / bureau d'études       | Expertise technique du réfrigérateur existant              | Contraintes techniques identifiées tôt          |
| Production / supply chain   | Capacité industrielle, approvisionnement en composants     | Visibilité sur les volumes et les délais        |
| Marketing / commercial      | Positionnement, prix, canaux de distribution               | Compréhension du marché et des usages           |
| Juridique / conformité      | Données personnelles, normes, certifications               | Risques réglementaires anticipés                |
| Utilisateurs finaux         | Acheteurs et usagers du réfrigérateur                      | Un produit utile, simple et fiable              |
| Distributeurs               | Revente du produit                                         | Un produit vendable et différenciant            |

---

## 3. Hypothèses initiales

Les hypothèses ci-dessous constituent le point de départ du projet. Chacune devra être confirmée ou invalidée par les analyses décrites dans le [plan de recherche](plan-de-recherche.md).

### 3.1 Utilisateurs

- **H-U1** — Une partie des foyers souhaite réduire le gaspillage alimentaire et suivre le contenu de son réfrigérateur à distance.
- **H-U2** — Les utilisateurs déjà équipés d'objets connectés sont plus enclins à adopter un réfrigérateur connecté.
- **H-U3** — Les fonctions connectées doivent rester simples d'usage pour être adoptées au quotidien.

### 3.2 Marché

- **H-M1** — Le marché du réfrigérateur connecté est en croissance et n'est pas encore saturé.
- **H-M2** — Il existe un positionnement prix accessible entre l'offre haut de gamme des concurrents et le réfrigérateur traditionnel.

### 3.3 Économie

- **H-E1** — Un réfrigérateur connecté permet une marge unitaire supérieure à celle du modèle traditionnel.
- **H-E2** — Des services associés (application, abonnement, partenariats) peuvent générer des revenus récurrents.

### 3.4 Technique

- **H-T1** — Le réfrigérateur peut intégrer des capteurs, un module de connectivité et une application mobile à partir de technologies existantes.
- **H-T2** — Le produit peut s'intégrer aux écosystèmes domotiques du marché.
- **H-T3** — La sécurité et la protection des données utilisateurs peuvent être garanties à un coût maîtrisé.

### 3.5 Opérationnel

- **H-O1** — Les lignes de production actuelles peuvent être adaptées sans investissement industriel majeur.
- **H-O2** — Les composants électroniques nécessaires sont disponibles auprès de fournisseurs fiables.
- **H-O3** — L'entreprise peut assurer la maintenance logicielle et le support après-vente du produit.

---

## 4. Périmètre

Le projet couvre :

- le **cadrage** de la phase d'idéation et de conception : étapes nécessaires, leur utilité, les outils et méthodes associés, leur ordre et leurs dépendances ;
- la **définition des analyses** à mener : étude de marché, recherche utilisateur, analyse concurrentielle ;
- la définition de la **démarche de validation de la faisabilité technique** : preuve de concept sur banc d'essai, ressources nécessaires et seuils de la décision D3, décrits dans la [feuille de route](feuille-de-route.md) ;
- l'élaboration d'une **feuille de route** de l'idéation et de la conception ;
- la construction d'un **plan de management de projet** : planification, ressources humaines et matérielles, budget, risques, communication ;
- la **stratégie de production et de livraison**, du cadrage jusqu'à la préparation de la commercialisation, planifiée dans le [Gantt](../02-plan-de-management/gantt.xlsx) (phases 6 à 9) et décrite dans le [plan de management de projet](../02-plan-de-management/pmp-maitre.md) ;
- la **communication** vers l'équipe projet et vers le conseil d'administration ;
- la préparation des éléments nécessaires à la **décision go / no-go**.

---

## 5. Hors périmètre

| Élément exclu | Justification |
|---------------|---------------|
| Conception d'un nouveau réfrigérateur (groupe froid, cuve, isolation) | Le produit s'appuie sur une plateforme frigorifique existante de l'entreprise. Seuls les modules connectés sont conçus. |
| Autres appareils connectés de la gamme (four, lave-linge, etc.) | Le projet vise un seul produit, pour valider le potentiel du connecté avant d'élargir la gamme. |
| Mise à niveau des réfrigérateurs déjà vendus | L'ajout de modules connectés sur des appareils existants pose des contraintes techniques et de garantie trop éloignées du projet. |
| Développement d'un écosystème domotique propre à l'entreprise | Le produit s'intègre aux écosystèmes existants du marché au lieu d'en créer un nouveau. |
| Revente des données utilisateurs à des tiers | Cette pratique est contraire à la confiance attendue par les utilisateurs et expose l'entreprise à un risque réglementaire. |
| Réalisation des études et de la preuve de concept | Le projet définit les analyses et la démarche de validation ; leur exécution relève des phases planifiées dans le Gantt. Seule une recherche documentaire sur sources publiques a été menée pour préparer la décision D1. |
| Utilisation du banc d'essai comme base du produit final | Le banc d'essai sert uniquement à vérifier la faisabilité technique. L'électronique et le logiciel des modules connectés sont conçus après la décision go / no-go. |
| Prise de la décision go / no-go | Le projet prépare la décision ; elle relève du conseil d'administration. |