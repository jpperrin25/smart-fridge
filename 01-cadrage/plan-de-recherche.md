# Plan de recherche - Smart Fridge

| Version | Date       | Objet                              |
|---------|------------|------------------------------------|
| 1.0     | 27-10-2026 | Version initiale                   |
| 1.1     | 30-11-2026 | Réduction du nombre de méthodes    |
| 1.2     | 15-12-2026 | Analyse concurrentielle placée après l'étude de marché |
| 1.3     | 17-12-2026 | Ajout de l'étude de faisabilité technique et opérationnelle |

Ce document décrit les analyses à mener pour confirmer ou invalider les hypothèses du [document de cadrage](document-de-cadrage.md). Pour chaque analyse, il précise l'objectif, les méthodes et les livrables attendus. Les analyses ne sont pas réalisées à ce stade.

---

## 1. Vue d'ensemble

| Analyse                  | Question principale                                         | Hypothèses traitées                    |
|--------------------------|-------------------------------------------------------------|----------------------------------------|
| Étude de marché          | Le marché est-il suffisamment grand et accessible ?         | H-M1, H-M2, H-E1, H-E2                 |
| Recherche utilisateur    | Le besoin est-il réel, et quels usages en découlent ?       | H-U1, H-U2, H-U3                       |
| Analyse concurrentielle  | Quel espace de différenciation reste disponible ?           | H-M1, H-M2, H-T2                       |
| Étude de faisabilité     | L'entreprise peut-elle concevoir, produire, sécuriser et maintenir le produit ? | H-T1, H-T3, H-O1, H-O2, H-O3 |

L'étude de faisabilité intervient après la décision de viabilité (D2) prévue par la [feuille de route](feuille-de-route.md). Elle s'appuie sur les résultats des trois premières analyses.

---

## 2. Étude de marché

### Objectifs

- Estimer la taille et la croissance du marché du réfrigérateur connecté.
- Identifier les segments de clientèle les plus porteurs.
- Évaluer les niveaux de prix pratiqués et le potentiel de revenus récurrents.
- Repérer les contraintes réglementaires et normatives applicables au produit.

### Méthodes

| Méthode                         | Description                                                                 |
|---------------------------------|-----------------------------------------------------------------------------|
| Recherche documentaire          | Rapports sectoriels, études d'instituts, données publiques sur l'électroménager et la maison connectée |
| Estimation TAM / SAM / SOM      | Marché total, marché adressable, part de marché atteignable                 |
| Segmentation                    | Découpage du marché par profil de foyer, niveau d'équipement et pouvoir d'achat |
| Analyse PESTEL                  | Facteurs politiques, économiques, sociaux, technologiques, environnementaux et légaux |

### Livrables attendus

- Une estimation chiffrée TAM / SAM / SOM, avec ses sources et ses hypothèses de calcul.
- Une segmentation qui désigne un ou deux segments prioritaires.
- Une fourchette de prix de vente indicative, établie à partir des prix observés sur le marché.
- Une analyse PESTEL, incluant une synthèse des contraintes réglementaires : protection des données, sécurité des objets connectés, normes électriques et radio.

---

## 3. Recherche utilisateur

### Objectifs

- Comprendre comment les foyers utilisent leur réfrigérateur aujourd'hui et ce qui les gêne.
- Vérifier que le besoin de suivi du contenu et de réduction du gaspillage existe.
- Identifier les fonctionnalités jugées utiles, superflues ou dissuasives.
- Mesurer les attentes et les réticences liées à la connectivité et aux données personnelles.

### Méthodes

| Méthode                     | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| Entretiens semi-directifs   | 15 à 20 entretiens individuels avec des profils de foyers variés            |
| Questionnaire en ligne      | Validation quantitative des tendances issues des entretiens (plusieurs centaines de répondants) |
| Personas                    | Formalisation des profils d'utilisateurs types                              |
| Priorisation MoSCoW         | Classement des fonctionnalités selon leur valeur perçue                     |

### Livrables attendus

- Une synthèse des entretiens.
- Les résultats du questionnaire, analysés statistiquement.
- Trois à cinq personas utilisateurs.
- Une liste de fonctionnalités priorisées.
- Un avis argumenté sur la validité des hypothèses H-U1 à H-U3.

---

## 4. Analyse concurrentielle

### Objectifs

- Identifier les concurrents directs (réfrigérateurs connectés) et indirects (applications, objets connectés tiers).
- Comparer leurs fonctionnalités, leurs prix, leurs écosystèmes et leur positionnement.
- Comprendre pourquoi certaines offres réussissent et d'autres échouent.
- Repérer un positionnement différenciant pour l'entreprise.

### Méthodes

| Méthode                        | Description                                                               |
|--------------------------------|---------------------------------------------------------------------------|
| Benchmark fonctionnel          | Grille comparative des fonctionnalités, prix et compatibilités            |
| Analyse des avis clients       | Étude des avis publiés sur les produits concurrents                       |
| Cartographie de positionnement | Placement des offres sur deux axes, par exemple prix et niveau de connectivité |
| Analyse SWOT                   | Forces, faiblesses, opportunités et menaces de l'entreprise face à la concurrence |

### Livrables attendus

- Une grille de benchmark des principales offres du marché.
- Une synthèse des points forts et des irritants relevés dans les avis clients.
- Une carte de positionnement qui fait ressortir les espaces libres.
- Une analyse SWOT.

---

## 5. Étude de faisabilité

### Objectifs

- Vérifier que les technologies nécessaires (capteurs, identification des produits, connectivité, cloud) existent et sont suffisamment matures.
- Mesurer la fiabilité de l'identification des produits sur un banc d'essai.
- Évaluer le coût et la disponibilité des composants auprès des fournisseurs.
- Vérifier que les modules connectés peuvent être intégrés sur la ligne de production existante et maintenus par le service après-vente.
- Identifier les exigences de cybersécurité et de protection des données applicables au produit.

### Méthodes

| Méthode                              | Description                                                                 |
|--------------------------------------|-----------------------------------------------------------------------------|
| Évaluation du niveau de maturité (TRL) | Niveau de maturité de chaque technologie clé, sur l'échelle de la Commission européenne |
| Preuve de concept sur banc d'essai   | Deux chaînes testées : capteur de température → ESP32 → application, et lecture du code-barres → catalogue Open Food Facts → application ; taux d'identification mesuré sur un lot de 50 produits |
| Consultation des fournisseurs        | Offres, prix et délais des fournisseurs déjà référencés pour les composants critiques |
| Audit de capacité industrielle       | Capacité des lignes de production et du service après-vente à intégrer et maintenir les modules connectés |
| Analyse de risques sécurité et RGPD  | Surfaces d'attaque, exigences de chiffrement et de contrôle d'accès, analyse d'impact sur la protection des données |

### Livrables attendus

- Une évaluation du niveau de maturité des technologies clés.
- Les résultats de la preuve de concept, dont le taux d'identification des produits.
- Un comparatif des offres fournisseurs : coûts, délais, second fournisseur pour chaque composant critique.
- Un rapport d'audit de la capacité industrielle et du support après-vente.
- Une analyse de risques sécurité et RGPD.
- Un rapport de faisabilité qui compare chaque résultat aux seuils de la décision D3 de la feuille de route.

---

## 6. Enchaînement des analyses

1. L'**étude de marché** est menée en premier. Elle identifie les segments prioritaires dont dépendent les deux autres analyses.
2. La **recherche utilisateur** et l'**analyse concurrentielle** démarrent ensuite en parallèle. La recherche utilisateur cible les segments prioritaires. L'analyse concurrentielle compare les offres présentes sur ces mêmes segments.
3. L'étude de marché et l'analyse concurrentielle sont confiées au même analyste marché. Les mener l'une après l'autre limite le nombre de ressources mobilisées sans allonger la phase de recherche, puisque l'analyse concurrentielle se termine avant la recherche utilisateur.
4. Les résultats des trois analyses sont croisés dans une **synthèse de recherche**. Celle-ci alimente la proposition de valeur et l'étude de faisabilité décrites dans la [feuille de route](feuille-de-route.md).
5. L'**étude de faisabilité** démarre après la décision de viabilité. Ses volets technique, fournisseurs, industriel et sécurité sont menés en parallèle, puis consolidés dans le rapport de faisabilité qui prépare la décision D3.