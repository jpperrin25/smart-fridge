# Proposition de budget - Smart Fridge

| Version | Date       | Objet |
|---------|------------|-------|
| 1.0     | 16-12-2026 | Version initiale : coûts par catégorie, avant et après la décision go / no-go, ponctuels et récurrents, provision pour risques, échéances budgétaires |
| 1.1     | 16-12-2026 | Échéances alignées sur les jalons budgétaires du Gantt 2.20 (5.12 et 6.8) |
| 1.2     | 16-12-2026 | Ajout de la levée des conditions de D1 et D2 (tâche 6.9, Gantt 2.21) : 30 jours-homme, recherche auprès des foyers déplacée après D4 |
| 1.3     | 17-12-2026 | Profils renommés : acheteur supply chain, responsable marketing et commercial ; montants inchangés |

Ce document chiffre les ressources de la [liste des ressources](liste-des-ressources.md) et la charge du [Gantt](gantt.xlsx) (version 2.23). Il distingue les coûts engagés avant la décision go / no-go (D4, 18/12/2026) de la demande de budget présentée au conseil pour la suite du projet. Les montants sont hors taxes.

---

## 1. Synthèse

| Catégorie | Type | Avant D4 | Après D4 | Total |
|---|---|---:|---:|---:|
| Ressources humaines (charge valorisée) | Ponctuel | 38 357 € | 549 200 € | 587 557 € |
| Matériel et logiciels | Ponctuel et récurrent | — | 25 900 € | 25 900 € |
| Banc d'essai et prototypes | Ponctuel | 260 € | 13 328 € | 13 588 € |
| Industrialisation | Ponctuel | — | 88 500 € | 88 500 € |
| Prestations externes | Ponctuel | 8 796 € | 130 000 € | 138 796 € |
| Provision pour risques | Ponctuel | — | 49 350 € | 49 350 € |
| **Total du projet** | | **47 413 €** | **856 278 €** | **903 691 €** |

**Demande de budget au conseil : 856 278 €**, pour les phases 6 à 9 et le pilotage après D4, dont 307 078 € de dépenses externes et 549 200 € de temps des équipes.

S'y ajoutent, hors budget du projet :
- l'achat des composants de la série initiale, soit **85 000 €** engagés le 12/03/2027 et couverts par les ventes (section 7) ;
- les coûts récurrents après le lancement, soit environ **90 400 € par an** (section 8).

---

## 2. Hypothèses de calcul

| Hypothèse | Valeur | Origine |
|---|---|---|
| Coût employeur | Salaire brut × 1,45 | Charges patronales d'un cadre estimées entre 42 % et 46 % du brut en 2026 ([MoiCombien](https://moicombien.fr/blog/cotisations-patronales-2026-taux-detaille-employeur), [Calcunet](https://calcunet.fr/articles/cout-reel-salarie-employeur-2026/)) |
| Jours travaillés par an | 218 | Plafond légal du forfait annuel en jours des cadres |
| Pilotage et expertise : chef de projet, product manager, architecte IoT, expert cybersécurité | 67 000 € brut par an, soit un coût employeur de **446 € par jour** | Chef de projet : 66 700 € en moyenne en 2026 ([Silkhom, via Blog du Modérateur](https://www.blogdumoderateur.com/salaires-informatique-digital-remunerations-2026/)) |
| Ingénierie, développement, études et marketing | 60 000 € brut par an, soit un coût employeur de **399 € par jour** | Ingénieur électronique embarquée expérimenté : 55 000 à 65 000 € ([Michael Page, 2026](https://www.michaelpage.fr/recrutement/tendances-rh/salaire-moyen-des-ingenieurs)), valeur médiane retenue |
| Qualité, achats, supply chain et support | 55 000 € brut par an, soit un coût employeur de **366 € par jour** | QA : 45 000 à 65 000 € ([Robert Half](https://www.roberthalf.com/fr/fr/tendances/guide-salaires/it-digital)), valeur médiane retenue |

Le temps des équipes internes est valorisé au coût employeur, même s'il ne donne pas lieu à un décaissement supplémentaire, afin de mesurer le coût complet du projet. Les montants marqués *hypothèse* n'ont pas de source externe et sont à confirmer par devis.

---

## 3. Ressources humaines

Charge par profil issue du Gantt (en jours-homme). La charge d'une tâche confiée à plusieurs profils est répartie à parts égales ; le pilotage (10.1) est réparti au prorata des jours avant et après D4.

| Profil | Coût employeur par jour | Charge avant D4 | Charge après D4 | Coût avant D4 | Coût après D4 |
|---|---:|---:|---:|---:|---:|
| Chef de projet | 446 € | 25,64 | 152 | 11 435 € | 67 792 € |
| Product manager | 446 € | 8,25 | 0 | 3 680 € | 0 € |
| Architecte IoT | 446 € | 10,5 | 25 | 4 683 € | 11 150 € |
| Expert cybersécurité | 446 € | 4 | 10 | 1 784 € | 4 460 € |
| Analyste marché | 399 € | 12,75 | 15 | 5 087 € | 5 985 € |
| UX researcher | 399 € | 13 | 45 | 5 187 € | 17 955 € |
| UX/UI designer | 399 € | 3 | 30 | 1 197 € | 11 970 € |
| Ingénieur électronique | 399 € | 7 | 160 | 2 793 € | 63 840 € |
| Développeur embarqué | 399 € | 0 | 160 | 0 € | 63 840 € |
| Développeur backend | 399 € | 0 | 160 | 0 € | 63 840 € |
| Développeur mobile | 399 € | 0 | 160 | 0 € | 63 840 € |
| Ingénieur industrialisation | 399 € | 4 | 240 | 1 596 € | 95 760 € |
| Ingénieur conformité | 399 € | 0 | 40 | 0 € | 15 960 € |
| Responsable marketing et commercial | 399 € | 0 | 40 | 0 € | 15 960 € |
| Ingénieur QA | 366 € | 0 | 90 | 0 € | 32 940 € |
| Acheteur supply chain | 366 € | 2,5 | 18 | 915 € | 6 588 € |
| Responsable support | 366 € | 0 | 20 | 0 € | 7 320 € |
| **Total** | | **90,64** | **1 365** | **38 357 €** | **549 200 €** |

---

## 4. Matériel, logiciels, banc d'essai et prototypes

| Poste | Calcul | Type | Montant | Origine |
|---|---|---|---:|---|
| Ordinateurs des 9 recrues | 9 × 2 000 € | Ponctuel | 18 000 € | Postes intermédiaires entre 1 500 € et 4 000 € ([Copeps](https://copeps.fr/actualites/meilleur-ordinateur-pour-petite-entreprise/)) |
| Smartphones de test | 6 × 400 € | Ponctuel | 2 400 € | *Hypothèse* |
| Outils de développement (dépôt, intégration continue, suivi des anomalies) | 10 comptes × 20 € × 11 mois | Récurrent | 2 200 € | *Hypothèse* |
| Environnements cloud de développement, recette et bêta | 4 × 75 € × 11 mois | Récurrent | 3 300 € | *Hypothèse* |
| Banc d'essai : produits de test et lecteurs de codes-barres | 50 × 4 € + 2 × 30 € | Ponctuel | 260 € | *Hypothèse* ; autres éléments issus du stock |
| Kits des prototypes | 22 × 164 € | Ponctuel | 3 608 € | Écran tactile 7 pouces avec microcontrôleur : environ 80 $, soit 74 € ([Waveshare](https://www.waveshare.com/product/esp32-related/displays/lcd-mipi.htm?dir=asc&mode=list)) ; caméra 15 €, capteurs 10 €, carte électronique 25 €, pièces d'intégration 40 € (*hypothèses*) |
| Réfrigérateurs des prototypes | 20 × 486 € | Ponctuel | 9 720 € | Valorisés au prix moyen d'un réfrigérateur en France (Gifam / GfK, via [LSA](https://www.lsa-conso.fr/le-gros-electromenager-a-la-fete,389796)), faute de coût de revient |

---

## 5. Industrialisation

| Poste | Calcul | Montant | Origine |
|---|---|---:|---|
| Outillage de montage des modules connectés | 1 ligne | 50 000 € | *Hypothèse*, à confirmer par l'audit industriel (4.3) |
| Banc de test de fin de ligne | 1 | 30 000 € | *Hypothèse*, à confirmer par l'audit industriel (4.3) |
| Composants de présérie | 100 × 85 € | 8 500 € | Nomenclature unitaire de série ci-dessous |

**Nomenclature unitaire de série (85 €)** : module microcontrôleur Wi-Fi 9 € (environ 10 $, [Waveshare](https://www.waveshare.com/product/esp32-related/displays/lcd-mipi.htm?dir=asc&mode=list)), écran tactile 7 pouces 38 € (41 $, [Waveshare](https://www.waveshare.com/product/esp32-related/displays.htm?dir=desc&p=1)), caméra 10 €, capteurs 5 €, carte électronique 8 €, alimentation et pièces mécaniques 15 € (*hypothèses*). Les prix publics des distributeurs sont un plafond : ils baissent avec les volumes et seront remplacés par les offres des fournisseurs (4.2).

---

## 6. Prestations externes

| Prestation | Calcul | Période | Montant | Origine |
|---|---|---|---:|---|
| Études sectorielles | 2 × 4 750 $ | Avant D4 | 8 796 € | Licence mono-utilisateur d'un rapport Mordor Intelligence ([GII Research](https://www.giiresearch.com/report/moi2116316-smart-refrigerator-market-share-analysis-industry.html)) |
| Questionnaire en ligne (tâche 6.9) | 400 répondants × 5 € | Après D4 | 2 000 € | Panels grand public à partir de 3 $ par questionnaire complété ([QuestionPro](https://www.questionpro.com/fr/help/micropanel-faq.html)) ; 5 € retenus pour un segment ciblé (*hypothèse*) |
| Indemnisation des entretiens (tâche 6.9) | 20 × 50 € | Après D4 | 1 000 € | *Hypothèse* |
| Bêta : recrutement et indemnisation de 10 foyers | 1 000 € + 10 × 100 € | Après D4 | 2 000 € | *Hypothèse* |
| Certification CE (radio, compatibilité électromagnétique, sécurité électrique, cybersécurité) | 1 campagne | Après D4 | 20 000 € | Coût total d'un marquage CE entre 5 000 € et 30 000 € pour la plupart des produits grand public ([Get Ready Compliance](https://getreadycompliance.eu/ce-marking/)) ; haut de fourchette retenu, le produit relevant de plusieurs directives |
| Cabinet de recrutement | 20 % × (6 × 60 000 € + 3 × 55 000 €) | Après D4 | 105 000 € | Honoraires de 18 % à 22 % du salaire annuel brut pour un ingénieur ([Optima Industrie](https://optima-industrie.com/prix-cabinet-recrutement-industrie/)) |

---

## 7. Provision pour risques

La provision couvre les risques du [registre des risques](registre-des-risques.md) dont le coût peut être estimé.

| Risque | Calcul | Montant |
|---|---|---:|
| R3 - Coût unitaire supérieur aux hypothèses | 10 % des composants de présérie et de série (1 100 × 85 €) | 9 350 € |
| R6 - Certification retardée ou refusée | Une seconde campagne d'essais | 20 000 € |
| R7 - Recrutement plus long que prévu | Prestataires en solution de repli, *hypothèse* | 20 000 € |
| **Total** | | **49 350 €** |

**Composants de la série initiale (hors budget du projet).** Les 1 000 kits de la série initiale (1 000 × 85 € = 85 000 €) sont engagés par le sponsor au jalon 6.8 (12/03/2027) et commandés le 15/03/2027 (tâche 8.3, hypothèses HP-20 et HP-21). Cet achat constitue du stock de production, revendu avec les appareils ; il n'entre pas dans le coût du projet mais doit être autorisé en même temps que le budget.

---

## 8. Coûts récurrents après le lancement

| Poste | Calcul | Coût annuel | Origine |
|---|---|---:|---|
| Maintenance logicielle et mises à jour de sécurité | 1 ETP d'ingénierie × 60 000 € × 1,45 | 87 000 € | *Hypothèse* ; les mises à jour de sécurité sont exigées sur la durée de support par le Cyber Resilience Act |
| Hébergement cloud des appareils | 1 000 appareils × 1 € | 1 000 € | Connexion permanente facturée environ 0,04 $ par appareil et par an ([AWS IoT Core](https://aws.amazon.com/iot-core/pricing/)) ; 1 € retenu pour inclure messages et stockage (*hypothèse*) |
| Outils de développement | 10 comptes × 20 € × 12 mois | 2 400 € | *Hypothèse* |
| **Total** | | **90 400 €** | |

Ces coûts sont à intégrer au calcul de la marge unitaire (seuil de D2 dans la feuille de route).

---

## 9. Échéances budgétaires

| Date | Événement | Montant engagé | Tâche du Gantt |
|---|---|---:|---|
| 18/12/2026 | Déblocage du budget après la décision go / no-go | 856 278 € autorisés | 5.12 |
| 21/12/2026 → 12/02/2027 | Recrutement : honoraires et postes des recrues | 123 000 € | 6.1 |
| 18/12/2026 | Réservation du laboratoire de certification | — | 8.1 |
| 18/01/2027 → 05/02/2027 | Recherche auprès des foyers (panel, indemnisation des entretiens) | 3 000 € | 6.9 |
| 12/03/2027 | Engagement de la commande de série par le sponsor | 93 500 €, dont 85 000 € de stock | 6.8 |
| 15/03/2027 | Commande des composants des prototypes, de la présérie et de la série initiale | 97 108 €, dont 85 000 € de stock | 6.7, 8.3 |
| 07/06/2027 → 27/08/2027 | Outillage et banc de fin de ligne | 80 000 € | 8.2 |
| 16/08/2027 → 08/10/2027 | Campagne de certification | 20 000 € | 8.1 |

L'engagement du 12/03/2027 est le plus important avant la validation des prototypes : il est suivi dans le registre des risques (R4).