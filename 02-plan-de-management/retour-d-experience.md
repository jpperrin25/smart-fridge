# Retour d'expérience - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 17-12-2026 | Version initiale |

Ce document analyse les difficultés rencontrées par l'équipe pendant la réalisation des livrables, leurs causes, la manière dont elles ont été traitées et les enseignements retenus. Il complète l'onglet « Versions » du [Gantt](gantt.xlsx) et les tableaux de versions des documents, qui décrivent chaque modification.

---

## 1. Difficultés, causes et enseignements

### 1.1 Livrables obligatoires commencés trop tard

- **Constat** : au point d'étape, le registre des risques, le budget, le PMP maître et les deux communications étaient des fichiers vides, alors que le Gantt les affichait avancés.
- **Cause** : l'effort s'est concentré sur le cadrage et le Gantt, sans vérifier régulièrement l'avancement de chaque livrable demandé ; les pourcentages du Gantt n'étaient pas comparés au contenu réel des fichiers.
- **Traitement** : rédaction des livrables manquants, puis mise à jour des pourcentages d'après l'état réel des documents (Gantt 2.22).
- **Enseignement** : suivre l'avancement à partir de la liste des livrables du sujet, et ne déclarer un pourcentage qu'au vu du document.

### 1.2 Travaux réalisés hors du périmètre du sujet

- **Constat** : un banc d'essai, une proposition de valeur et un rapport de faisabilité ont été produits comme si les études avaient été menées, alors que le sujet demande de définir les actions sans les réaliser.
- **Cause** : lecture incomplète du sujet, et confusion entre le projet de l'entreprise, que l'on planifie, et le travail de l'équipe, qui produit les livrables.
- **Traitement** : suppression des documents hors périmètre ; la preuve de concept devient une démarche de validation décrite dans la feuille de route ; les phases 3 et 4 sont déclarées non exécutées (hypothèse HP-18) ; seule la recherche documentaire, utile à la décision D1, est conservée.
- **Enseignement** : relire le sujet avant chaque nouveau document, et ne produire que les livrables demandés.

### 1.3 Incohérences entre les documents

- **Constat** : deux versions du Gantt coexistaient ; le README annonçait 4 h par personne et par semaine quand le Gantt comptait en ETP ; des liens pointaient vers des fichiers supprimés ; les décisions D1 à D3 étaient à 0 % alors que les phases suivantes avaient démarré.
- **Cause** : les modifications d'un document n'étaient pas reportées dans ceux qui en dépendent, et aucune relecture croisée n'était planifiée.
- **Traitement** : un seul Gantt ; distinction explicite, dans le README, entre l'équipe de l'entreprise (ETP) et l'équipe étudiante ; liens corrigés ; décision D1 prise sous condition (hypothèse HP-17) ; revue qualité des livrables planifiée (tâche 5.10).
- **Enseignement** : à chaque modification, mettre à jour les documents qui en dépendent, et relire l'ensemble avant chaque échéance.

### 1.4 Chiffres sans justification

- **Constat** : plusieurs seuils et quantités (seuils de décision, durées, délais d'approvisionnement) n'avaient pas d'origine indiquée ; certains se sont révélés irréalistes, comme les 12 semaines de livraison des composants face aux 26 semaines constatées sur le marché.
- **Cause** : estimations posées sans recherche de source ni mention de leur statut.
- **Traitement** : chaque chiffre indique désormais sa source, ou précise qu'il s'agit d'une hypothèse ou d'une proposition de l'équipe ; la commande de série est avancée et son délai porté à 26 semaines (hypothèse HP-20).
- **Enseignement** : vérifier les hypothèses de délai et de coût sur des sources récentes avant de les intégrer au planning.

### 1.5 Contenu trop abondant

- **Constat** : 18 risques, de nombreuses méthodes citées sans être retenues, des tableaux qui se répétaient d'un document à l'autre.
- **Cause** : recherche d'exhaustivité plutôt que de pertinence.
- **Traitement** : registre resserré sur 7 risques majeurs, sources alignées sur les méthodes réellement retenues, documents synthétisés.
- **Enseignement** : sélectionner ce qui sert la décision, et renvoyer vers un document plutôt que de répéter son contenu.

---

## 2. Adaptations du planning

| Imprévu | Adaptation | Trace |
|---|---|---|
| Décision go / no-go fixée au 18/12/2026, alors que le planning initial la plaçait bien plus tard dans l'année | Phases de cadrage à décision comprimées de 28 à 8 semaines pour tenir cette date, date de début décalée | Gantt, onglet « Versions » et hypothèse HP-14 |
| Recherche primaire non réalisable dans le cadre du sujet | D1 prise sous condition ; conditions levées avant l'engagement de la commande de série (tâche 6.9) | Gantt, hypothèses HP-17 et HP-22 |
| Études de viabilité et de faisabilité non exécutées | Phases 3 et 4 maintenues dans le planning mais déclarées non exécutées | Gantt, hypothèse HP-18 |
| Délais de livraison des composants supérieurs aux hypothèses | Commande de série avancée à la validation de la nomenclature, délai de 26 semaines | Gantt, hypothèse HP-20 ; registre des risques, R4 |
| Exigences de cybersécurité vérifiées à la certification | Ajout d'un audit de sécurité avant la certification (tâche 7.7) | Gantt, hypothèse HP-19 |
| Contraintes budgétaires absentes du planning | Ajout des jalons de déblocage du budget (5.12) et d'engagement de la commande de série (6.8) | Gantt, hypothèse HP-21 |