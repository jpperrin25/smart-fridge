# Registre des risques — Smart Fridge

**Version :** 1.1 — document de travail pour revue humaine\
**Date :** 15 décembre 2026\
**Référence :** Gantt V2.12 daté du 15/12/2026 (`gantt.xlsx`, nom indiqué dans le dépôt local inspecté en lecture seule). Fenêtre planifiée : 26/10/2026–17/12/2027; 54 tâches WBS; D4 au 18/12/2026.\
**Périmètre :** étude de désirabilité, viabilité et faisabilité; préparation d’une décision D4. Les phases 6 à 9 sont conditionnelles à un Go humain.

## Méthode et statut

Échelle qualitative de 1 à 5 : probabilité (P) et impact (I), 1 = faible et 5 = très élevé. P×I sert à prioriser l’attention, pas à calculer une perte financière. Les évaluations sont des **estimations initiales**, à réviser avec les responsables métiers et les éléments de l’étude. Aucun risque résiduel ou décision d’acceptation n’est réputé validé.

Les entreprises et tarifs de `../04-references/Plaquettes_fictives/` sont des **exemples fictifs** et ne constituent ni fournisseurs qualifiés ni devis. Les risques fournisseurs doivent être réévalués sur des consultations réelles.

## Registre

> Baseline de travail : Gantt V2.12, 54 tâches WBS, du 26/10/2026 au 17/12/2027. D4 est planifié le 18/12/2026. La séquence intrajournalière entre les livrables 5.8/5.9 et D4 reste à confirmer. HP-14 fixe la date du jalon; toute modification doit suivre le contrôle de changement.

| ID | Risque / cause | P | I | Score | Prévention et réponse | Pilote fonctionnel | Phase / tâche Gantt | Indicateur ou preuve de suivi |
|---|---|---:|---:|---:|---|---|---|---|
| R01 | Besoin utilisateur insuffisant ou concentré sur un segment trop restreint; hypothèses initiales prises pour des faits. | 3 | 5 | 15 | Mener la recherche prévue; distinguer résultats, biais et hypothèses; fixer un critère D1 avec le sponsor. Si le besoin n’est pas confirmé, revoir les segments ou arrêter. | UX Researcher / Sponsor | 2.1–2.5, D1 | Protocole, sources, résultats et décision D1 |
| R02 | Marché, prix ou concurrence mal évalués, menant à une proposition sans différenciation ou trop coûteuse. | 3 | 4 | 12 | Sourcer et dater les données; comparer périmètres et modèles; tester plusieurs scénarios; documenter les incertitudes et sensibilités. | Analyste marché | 2.1–2.2, 3.2 | Benchmark sourcé, segments et hypothèses de prix |
| R03 | Modèle économique non viable après coût des composants, cloud, support, garantie, retours ou commissions. | 3 | 5 | 15 | Construire des scénarios bas/central/haut; séparer ponctuel et récurrent; expliciter marges et coûts omis; demander arbitrage D2. Ne pas traiter une estimation comme un budget approuvé. | Product Manager / Finance / Sponsor | 3.2–3.3, 5.6 | Hypothèses, calculs, sensibilités et décision D2 |
| R04 | Intégration de capteurs, caméra, lecteur ou module radio incompatible avec la plateforme frigorifique (volume, froid, humidité, nettoyage, alimentation, CEM). | 3 | 5 | 15 | Obtenir la documentation de plateforme; étudier l’architecture et une preuve ciblée sans installation sur un vrai appareil; comparer options et contraintes. | Architecte IoT / R&D | 4.1, 6.2–6.4* | Architecture, essais et limites consignés |
| R05 | Inventaire automatique incomplet ou erroné : occlusion, éclairage, emballages inconnus, confusion ajout/retrait, zones non vues. | 4 | 4 | 16 | Étudier caméra et scan; garder correction/saisie manuelle; définir taux d’erreur acceptable et fallback; ne pas promettre un inventaire exhaustif. | Product Manager / UX / Architecte IoT | 2.3–2.4, 4.1, 5.1 | Scénarios, erreurs, cas inconnus et retours utilisateurs |
| R06 | Quantités restantes et portions entamées mal estimées; recettes incompatibles avec les quantités disponibles ou unités. | 4 | 4 | 16 | Définir les cas de lots et portions; comparer scan, saisie et pesée pour bacs dédiés; afficher l’incertitude et permettre la correction. | Product Manager / UX Researcher / R&D | 2.3–2.4, 4.1, 5.1 | Cas d’usage et critères fonctionnels |
| R07 | Mesures de température inexactes ou non représentatives; fausse impression de sécurité alimentaire. | 3 | 5 | 15 | Définir placement, nombre de sondes, calibration, tolérances et gestion de panne; distinguer prototype et produit; exclure toute promesse alimentaire sans validation compétente. | Architecte IoT / Qualité | 4.1, 6.4*, 7.5* | Plan de mesure, étalonnage et limites |
| R08 | Fuite, accès non autorisé ou collecte excessive (habitudes, inventaire, images, comptes et foyer). | 3 | 5 | 15 | Cartographier données/flux; minimisation, contrôle d’accès, chiffrement, durée limitée, suppression et privacy-by-design; évaluer les obligations avec DPO/juridique. | Expert cybersécurité / DPO | 4.4, 6.2*, 7.2–7.3* | Cartographie et analyse de risques |
| R09 | Exigences applicables sous-estimées (RGPD, radio, CEM, sécurité électrique, logiciel, notices ou obligations produit). | 3 | 5 | 15 | Qualifier les exigences avec experts compétents; intégrer contraintes dès la conception; identifier laboratoires, preuves et délais; ne pas annoncer une conformité avant essais/certification. | Juridique / Ingénieur conformité | 4.4, 8.1* | Registre d’exigences et plan de conformité |
| R10 | Rupture, délai long, obsolescence ou variabilité qualité des composants électroniques/radio. | 3 | 4 | 12 | Consulter plusieurs sources réelles; vérifier disponibilité, MOQ, cycle de vie, alternatives, traçabilité et garanties; séparer shortlist et achat approuvé. | Acheteur / Supply chain | 4.2, 6.4*, 7.4* | Comparatif de devis réels et alternatives |
| R11 | Coûts et délais d’industrialisation, outillage, assemblage, réparation et contrôle dépassent les hypothèses. | 3 | 5 | 15 | Auditer capacité et procédés existants; obtenir coûts industriels distincts du prix prototype; réaliser revue de fabricabilité/réparabilité avant investissement. | Ingénieur industrialisation | 4.3, 8.2*, 8.3* | Écarts, coûts, capacités et plan industriel |
| R12 | Dépendance aux services cloud, API, écosystèmes domotiques ou fournisseurs logiciels; changement de conditions ou interruption. | 3 | 4 | 12 | Identifier dépendances, propriété des données, coûts, SLA, limites et plan de sortie; interfaces documentées et fonctionnement dégradé. | Architecte IoT / Développeur Backend | 4.1, 6.2*, 7.2* | Architecture, registre des dépendances et panne |
| R13 | Cyberattaque ou mise à jour défaillante sur un appareil en service, compromettant comptes, données ou disponibilité. | 3 | 5 | 15 | Définir cycle de vie sécurité, identité appareils, mises à jour signées, gestion vulnérabilités, journalisation et réponse à incident; prévoir support de longue durée. | Expert cybersécurité / R&D | 4.4, 6.2*, 7.1–7.2* | Exigences sécurité et plan de maintenance |
| R14 | SAV, réparabilité, mises à jour et support sous-dimensionnés; hausse des retours et atteinte à la confiance. | 3 | 4 | 12 | Évaluer diagnostic, pièces remplaçables, garantie, formation et durée de support; estimer coût total de service et retrait de composants. | Responsable support / SAV | 4.3, 9.2* | Parcours SAV, coûts et capacité |
| R15 | Planning V2.12 trop optimiste ou ressources indisponibles; hypothèses de décisions favorables prises pour des certitudes. | 4 | 5 | 20 | Maintenir D1–D4 comme gates humains; vérifier capacité, congés, recrutements (hypothèse 8 semaines) et délais labo; recalculer le planning à chaque décision; aucune phase 6–9 sans Go explicite. | Chef de projet / Sponsor | 1–10, surtout 5.10 revue qualité et 5.11 D4 | Revue chemin critique, décisions et plan révisé |
| R16 | Erreur d’interface, Wi-Fi ou perte d’alimentation empêchant mesure, transmission ou alertes. | 3 | 4 | 12 | Définir fonctionnement hors ligne, reprise, indicateur de donnée périmée, alertes de perte capteur et tests panne/redémarrage; limiter les données de journalisation. | Architecte IoT / QA | 4.1, 7.5* | Tests déconnexion, redémarrage, capteur absent et reprise |
| R17 | Test bêta expose des données personnelles ou fait interpréter le prototype comme un appareil validé. | 2 | 5 | 10 | Utiliser un protocole approuvé; minimiser les données; expliquer le caractère expérimental; recueillir consentement et gérer suppression/incident. | UX Researcher / DPO | 2.3, 7.6* | Protocole, information et registre de données |
| R18 | Plaquettes fournisseurs fictives ou fourchettes inventées confondues avec acteurs, offres ou prix réels. | 3 | 4 | 12 | Garder « FICTIF — estimation non contractuelle » sur chaque fiche; liens sources uniquement exemples techniques; remplacer par devis datés avant décision budgétaire ou achat. | Acheteur / Chef de projet | 4.2, 5.4–5.6 | Marquage vérifié et devis réels archivés |

\* Les tâches après D4 sont le scénario conditionnel du Gantt; aucune mobilisation sans Go humain explicite.

## Catégories et conséquences principales

| ID | Catégorie | Conséquence principale si le risque survient |
|---|---|---|
| R01 | Besoin / utilisateur | Concept sans demande suffisante; D1 reporté ou No-Go. |
| R02 | Marché / concurrence | Positionnement ou prix non différenciant; décision de viabilité faussée. |
| R03 | Financier / modèle économique | Marge insuffisante ou coûts récurrents sous-estimés; D2 non démontrable. |
| R04 | Technique / intégration IoT | Architecture incompatible, re-conception ou impossibilité d'intégration. |
| R05 | UX / vision et inventaire | Inventaire erroné, perte de confiance, saisies correctives excessives. |
| R06 | Données / quantités et recettes | Quantités incohérentes, recommandations inadaptées ou gaspillage accru. |
| R07 | Qualité / sécurité alimentaire | Mesure trompeuse pouvant être prise pour une garantie sanitaire. |
| R08 | Cybersécurité / vie privée | Accès indu, fuite de données ou obligations de notification et remédiation. |
| R09 | Juridique / conformité | Essais, conception ou lancement retardés; déclarations de conformité incorrectes. |
| R10 | Fournisseurs / approvisionnement | Retard, rupture ou substitution qui affecte le coût et le chemin critique. |
| R11 | Industrialisation / qualité produit | Surcoûts, rendement insuffisant, réparabilité ou capacité de production inadéquate. |
| R12 | Fournisseurs logiciels / continuité | Interruption, hausse de coûts ou dépendance sans solution de repli. |
| R13 | Cybersécurité produit / maintenance | Vulnérabilité persistante, indisponibilité ou atteinte aux utilisateurs. |
| R14 | SAV / exploitation | Délais de réparation et coûts de service incompatibles avec l'expérience promise. |
| R15 | Planning / ressources / gouvernance | Chemin critique irréaliste et décision Go prise sans capacité ou preuves suffisantes. |
| R16 | Fiabilité / disponibilité technique | Données anciennes ou alertes manquées après panne réseau ou capteur. |
| R17 | Recherche / protection des participants | Préjudice aux participants, données collectées sans garanties, bêta suspendue. |
| R18 | Gouvernance des sources / réputation | Supports fictifs pris pour devis ou acteurs réels; décision budgétaire induite en erreur. |

## Plan de traitement — 18 risques

### Cible de tolérance

Le risque zéro absolu ne peut pas être démontré pour un projet réel. L’objectif de pilotage est **zéro risque critique non traité ou accepté par défaut** : aucun jalon Go ne passe si un risque élevé, inconnu ou sans responsable/preuve reste ouvert. Une acceptation résiduelle ne peut être faite que par le décideur autorisé, par écrit, après présentation des options et conséquences. Les scores résiduels ne sont pas inventés ci-dessous : ils seront réévalués après vérification des contrôles.

**État au 15/12/2026 :** 18 risques identifiés; 18 actions à exécuter; 0 contrôle déclaré vérifié; 0 risque clos. Le tableau est un plan de traitement, pas une preuve d’exécution ni une promesse de risque nul.

| ID | Action de traitement avant le jalon pertinent | Preuve obligatoire | Déclencheur et réponse | Statut / cible résiduelle |
|---|---|---|---|---|
| R01 | Réaliser des entretiens avec profils variés selon un protocole, consigner biais et contre-exemples; définir avant analyse le seuil de preuve attendu pour D1. | Protocole, résultats anonymisés, limites et décision signée D1. | Besoin non confirmé ou résultats contradictoires : compléter l’étude, réduire le segment ou No-Go; ne pas transformer une hypothèse en exigence. | Ouvert; aucun risque résiduel évalué. D1 bloqué si preuve insuffisante. |
| R02 | Comparer les solutions à partir de pages/prix publics datés et d’offres réellement comparables; identifier les écarts de périmètre et les inconnues. | Benchmark sourcé, dates de consultation, hypothèses de comparaison. | Données non comparables ou prix introuvables : marquer « inconnu », obtenir une donnée fiable ou exclure l’affirmation du dossier. | Ouvert; re-score après preuves. |
| R03 | Construire un modèle bas/central/haut avec BOM, cloud, garantie, retours, SAV, logistique et marge; tester les sensibilités et distinguer estimation de devis. | Calcul relu, sources, hypothèses, seuils économiques et décision D2. | Modèle déficitaire ou coûts essentiels non chiffrés : revoir le concept/prix ou No-Go; aucun budget réputé approuvé. | Ouvert; D2 bloqué tant que la viabilité reste inconnue. |
| R04 | Obtenir la documentation d’interface du réfrigérateur cible; comparer une architecture non intrusive et limiter les preuves au banc basse tension. | Schéma d’architecture, interfaces confirmées, analyse des contraintes et limites d’essai. | Documentation absente ou modification du circuit/appareil nécessaire : classer la faisabilité comme inconnue, ne pas installer sur un réfrigérateur réel. | Ouvert; D3 bloqué si interface/compatibilité non démontrée. |
| R05 | Définir les niveaux de confiance et le comportement d’incertitude; demander confirmation manuelle avant ajout, retrait ou quantité incertaine; mesurer les erreurs sur cas représentatifs. | Jeu d’essai, taux observés, seuil d’acceptation approuvé, démonstration du repli manuel. | Erreurs au-dessus du seuil ou emballage inconnu : suspendre l’automatisation et basculer en saisie/scan confirmé. | Ouvert; automatisation non autorisée avant seuil approuvé. |
| R06 | Définir les lots/quantités restantes et unités; préserver le stock déclaré par l’utilisateur comme référence et permettre correction explicite de toute portion entamée. | Cas d’usage et tests couvrant lot partiel, unités, correction et recette incompatible. | Quantité estimée ou unité ambiguë : ne pas décrémenter automatiquement; demander une confirmation. | Ouvert; re-score après tests d’usage. |
| R07 | Garder le prototype sur banc USB basse tension; séparer clairement toute mesure pédagogique d’une mesure de conservation alimentaire; prévoir calibration et vérification métrologique par personne compétente pour toute allégation future. | Rapport de calibration/essai applicable, libellé de démonstration, preuve d’absence de connexion au circuit frigorifique/secteur. | Mesure hors tolérance, sonde défaillante ou interprétation comme garantie alimentaire : arrêter la démo, corriger la communication et exclure toute allégation. | Ouvert; aucune validation alimentaire. Toute activité produit réelle reste bloquée sans expertise et essais adaptés. |
| R08 | Cartographier finalités, données, flux, accès et durées; réduire les images/données au minimum, ne pas conserver d’images brutes par défaut, protéger les comptes et prévoir suppression/export. | Cartographie, durée et justification, contrôle d’accès, preuve de suppression; revue DPO/juridique avant bêta. | Collecte non prévue, accès indu ou demande d’effacement non traitée : suspendre la collecte, isoler l’accès et suivre la procédure d’incident. | Ouvert; bêta bloquée jusqu’à revue et mesures vérifiées. |
| R09 | Faire qualifier par un spécialiste les textes et procédures applicables à la configuration et à la date de mise sur le marché; demander une proposition de parcours de conformité et de coûts. | Note de qualification datée, matrice exigences/essais/dossier, avis du laboratoire compétent. | Incertitude sur classification, exigences ou calendrier : aucune déclaration CE/conformité ni commercialisation; reporter le jalon. | Ouvert; lancement bloqué jusqu’à conformité démontrée. |
| R10 | Lister les références réelles critiques; demander au moins deux sources réelles lorsque possible, vérifier cycle de vie, disponibilité, MOQ, traçabilité, délais et alternatives; ne jamais acheter sur la base de la plaquette fictive. | Comparatif daté, devis/confirmations réels et dossier d’alternative pour chaque pièce critique. | Pièce indisponible, obsolète ou sans traçabilité : remplacer/réarchitecturer ou arrêter l’achat; replanifier le délai. | Ouvert; aucun fournisseur fictif qualifié; re-score après consultations réelles. |
| R11 | Faire une revue de fabricabilité, réparabilité et coûts avec un industriel; séparer coût unitaire, outillage, contrôle qualité, rebuts et SAV; ne lancer aucune présérie sans Go. | Revue industrielle, hypothèses et devis réels, capacité et critères qualité documentés. | Coût/capacité ou contrôle qualité inconnus : suspendre présérie et investissement; réviser le business case. | Ouvert; production bloquée tant que preuves industrielles absentes. |
| R12 | Inventorier services, API, tarifs, limites et conditions; définir export des données, interface remplaçable et mode dégradé hors ligne. | Registre de dépendances, plan de sortie, estimation de coût à volume et test de panne/indisponibilité. | Hausse de prix, API retirée ou panne longue : activer mode dégradé, migrer ou supprimer la dépendance; revoir le budget. | Ouvert; re-score après preuve de portabilité et coûts. |
| R13 | Établir un modèle de menace et des exigences de cycle de vie : identité appareil, secrets, mises à jour signées, vulnérabilités, support, journalisation et réponse à incident; qualifier le calendrier juridique avec un spécialiste. | Modèle de menace, plan d’update/support, tests de sécurité et parcours de signalement. | Vulnérabilité critique, absence de mise à jour sûre ou support trop court : bloquer bêta/lancement concerné, corriger et notifier selon avis compétent. | Ouvert; mise sur le marché bloquée sans mesures et conformité applicables. |
| R14 | Décrire diagnostic, réparation, pièces remplaçables, garantie, formation, délais de réponse et durée de support; estimer le coût sur la durée de vie prévue. | Parcours SAV, coûts/sources, disponibilité de pièces et accord de capacité. | Aucun réparateur/pièce ou coût de support soutenable : revoir design/prix ou ne pas lancer. | Ouvert; re-score après validation SAV réelle. |
| R15 | Rebaseliner charge et dates à partir des 54 tâches WBS du Gantt V2.12 reçu le 15/12/2026, de la capacité réellement disponible, des dépendances, des rôles et des délais. Les pointeurs locaux `origin/main` et `school/main` sont tous deux alignés sur le commit `a0fd032`, et le dernier commit connu les décrit comme synchronisés; un fetch réseau frais n’a toutefois pas été vérifié (GitHub MCP retourne 404 pour le dépôt école et la résolution DNS GitHub est indisponible sur l’hôte). Linear est aligné sur V2.12 pour les 54 tâches Gantt, mais les capacités et affectations restent à valider par l’équipe. | Gantt versionné, total de charge recalculé, capacité signée par les deux contributeurs, journal des arbitrages et critères Go/No-Go. | Écart entre charge et capacité, divergence entre copies Git ou propriétaire indisponible : aucun Go par défaut. HP-14 fixe D4 au 18/12/2026; le Conseil statue à cette date, ou approuve formellement un changement de baseline avant le jalon. | **Ouvert — risque bloquant prioritaire.** Aucun Go sans rebaseline/capacité et accord humain; la date fixe est gérée conformément à HP-14. |
| R16 | Concevoir état « donnée périmée », signal de perte capteur/Wi-Fi et reprise contrôlée; tester capteur absent, valeur invalide, coupure, redémarrage et reconnexion. | Résultats de tests de panne, journaux de reprise et démonstration de l’alerte de défaut. | Donnée silencieusement périmée ou reprise non maîtrisée : désactiver l’alerte concernée et corriger avant validation. | Ouvert; validation technique conditionnée aux tests. |
| R17 | Pas de bêta utilisateur avant protocole, information/consentement, minimisation, durée de conservation et procédure d’incident approuvés; utiliser données synthétiques pour la préparation. | Protocole approuvé, notice/consentement, registre de données, preuve de suppression et revue responsable. | Consentement absent, collecte excessive ou incident : ne pas démarrer/arrêter l’essai, protéger les participants et traiter l’incident. | Ouvert; bêta bloquée jusqu’aux preuves. |
| R18 | Apposer visiblement « FICTIF — exemple pédagogique, prix non contractuel » sur les fiches et le budget; garder plaquettes séparées des devis réels et vérifier les liens avant présentation. | Contrôle de chaque page, CSV et support de défense; registre séparé des devis réels. | Une fiche interprétée comme réelle ou devis : corriger/retirer le support avant diffusion et clarifier auprès du destinataire. | Ouvert jusqu’au contrôle des supports; objectif de confusion nulle. |

### Règle de clôture d’un risque

Un risque n’est clos que lorsque le pilote fonctionnel désigné a fourni la preuve de mise en place, vérifié l’efficacité du contrôle, réévalué probabilité/impact résiduels et fait approuver l’acceptation du risque restant par l’autorité compétente. Un contrôle seulement prévu ne réduit pas le score. Les risques liés au droit, à la sécurité électrique, à la sécurité alimentaire ou à la cybersécurité exigent une revue par les personnes compétentes; le registre ne constitue pas un avis juridique ni une certification.

### Où suivre les risques, les actions et les décisions

- **Registre maître :** `registre-des-risques.md` — description, P/I, traitement, propriétaire fonctionnel, preuves, déclencheur, résiduel et statut de chaque R01–R18.
- **Action et preuve d’exécution :** tickets Linear correspondants aux WBS listés dans la table ci-dessous; JEA-18 suit le livrable du registre. Linear consigne le travail et son état, pas l’approbation d’une décision de gouvernance.
- **Décision prise :** `../06-validation/journal-des-decisions.md` — date et décideur, risque lié, options considérées, choix et justification, preuve, risque résiduel accepté/rejeté et date de revue. Reporter dans le registre l’ID de décision `D-AAAA-MM-JJ-NN`.
- **État actuel :** seules les règles de pilotage ci-dessous sont actées. Aucune décision de traitement ou d’acceptation spécifique R01–R18 n’est enregistrée; les mesures du tableau sont des propositions ouvertes.

| Risque | Tickets Linear liés | Référence de décision |
|---|---|---|
| R01 | JEA-25, JEA-26, JEA-22 | D1 à consigner dans `../06-validation/journal-des-decisions.md` |
| R02 | JEA-23, JEA-24 | Décision de marché à consigner après preuves |
| R03 | JEA-28, JEA-29, JEA-17 | D2 et budget à consigner après preuves |
| R04 | JEA-30, JEA-8, JEA-37 | Décision de faisabilité à consigner |
| R05 | JEA-25, JEA-26, JEA-30, JEA-35, JEA-41 | Seuil de confiance et repli à décider |
| R06 | JEA-25, JEA-26, JEA-30, JEA-35, JEA-41 | Règles des portions/quantités à décider |
| R07 | JEA-30, JEA-37, JEA-55, JEA-56 | Limites et validation de mesure à décider |
| R08 | JEA-32, JEA-8, JEA-40, JEA-41, JEA-57 | Revue données/DPO à consigner |
| R09 | JEA-32, JEA-56, JEA-59 | Qualification réglementaire à consigner |
| R10 | JEA-36, JEA-37, JEA-58, JEA-59 | Choix fournisseur après devis réels |
| R11 | JEA-31, JEA-59, JEA-60, JEA-63 | Décision industrielle à consigner |
| R12 | JEA-30, JEA-8, JEA-40, JEA-55 | Choix de services et sortie à consigner |
| R13 | JEA-32, JEA-8, JEA-39, JEA-40, JEA-55, JEA-56 | Décision cyber/conformité à consigner |
| R14 | JEA-31, JEA-64, JEA-65 | Décision de support à consigner |
| R15 | JEA-14, JEA-18, JEA-42, JEA-69, JEA-65 | Rebaseline, revue qualité et choix formel au D4; aucun Go automatique |
| R16 | JEA-30, JEA-37, JEA-39, JEA-40, JEA-55 | Seuils et mode dégradé à décider |
| R17 | JEA-25, JEA-32, JEA-57 | Bêta soumise à protocole et approbation |
| R18 | JEA-36, JEA-16, JEA-17, JEA-18, JEA-54 | Aucun prix fictif ne vaut devis/choix fournisseur |


## Gouvernance et suivi

- Revoir le registre aux jalons D1, D2, D3 et avant le dossier D4; le tenir à jour à chaque changement de périmètre, fournisseur, architecture, coût ou calendrier.
- Attribuer un responsable nominatif uniquement après accord de l’équipe. Les pilotes du tableau sont des **rôles fonctionnels prévus au Gantt**, pas des affectations confirmées.
- Documenter pour chaque risque important son état, les preuves, le risque résiduel et la décision d’acceptation.
- L’acceptation d’un risque majeur, un Go/No-Go, un achat, un recrutement ou un investissement exige une validation humaine appropriée.
- Pour le banc pédagogique indépendant, conserver les limites de `05-prototype/` : basse tension USB, pas d’installation dans un réfrigérateur, pas de 230 V, pas de contrôle compresseur, pas de validation alimentaire ni d’industrialisation.

## Références internes

- `../01-cadrage/document-de-cadrage.md` — périmètre, hypothèses et parties prenantes.
- `../01-cadrage/plan-de-recherche.md` — études et méthodes prévues.
- `../01-cadrage/feuille-de-route.md` — validations et scénarios de retour.
- `gantt.xlsx` — dates, tâches, prédécesseurs et hypothèses HP-01 à HP-12.
- `budget.md` — estimations à consolider; aucun budget confirmé à la date de cette proposition.
- `liste-des-ressources.md` et `profils-et-competences.md` — ressources prévues, non affectations réelles.
- `../05-prototype/perimetre-prototype.md` et `../05-prototype/plan-de-test.md` — banc indépendant et ses limites.
- Dossier `04-references/Plaquettes_fictives/` — personas et fournisseurs illustratifs, distincts des sources de marché et devis.

## Sources réglementaires vérifiées le 15/12/2026

- [Règlement (UE) 2024/2847 — Cyber Resilience Act (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R2847) : application générale à partir du 11/12/2027; certaines obligations prennent effet plus tôt. Applicabilité au produit exact à qualifier.
- [Directive 2014/53/UE — équipements radio, version consolidée 30/05/2026 (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2014/53/oj/eng) : exigences applicables selon la configuration et la mise sur le marché.
- [Règlement délégué (UE) 2026/339 (EUR-Lex)](https://eur-lex.europa.eu/eli/reg_del/2026/339/oj) : abroge le règlement délégué 2022/30 à partir du 11/12/2027; vérifier le régime transitoire et la configuration radio.
- [Directive 2014/30/UE — compatibilité électromagnétique, version consolidée 30/05/2026 (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2014/30/2026-05-30/eng) et [Directive 2014/35/UE — matériel électrique dans certaines limites de tension (EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2014/35/oj?locale=fr) : champ d’application à confirmer par spécialiste.
- [CNIL — grands principes de protection des données personnelles](https://www.cnil.fr/fr/cnil-direct/question/quels-sont-les-grands-principes-des-regles-de-protection-des-donnees) : finalité, minimisation, conservation limitée, sécurité/confidentialité.

Ces références signalent les domaines à examiner; elles ne concluent pas que le prototype ou le futur produit est conforme, ni ne remplacent une analyse juridique/technique à jour.
