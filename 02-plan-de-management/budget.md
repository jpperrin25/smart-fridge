# Proposition de budget — Smart Fridge

**Version :** 1.0 — base de travail Gantt V2.12 (15/12/2026)\
**Statut :** estimation pédagogique, aucun montant autorisé ou devis réel validé.

## 1. Méthode et limites

Le Gantt V2.12 indique les charges en jours-homme (j/h). Le coût de main-d’œuvre se calcule ainsi :

> **Coût humain = somme (charge j/h du profil × coût journalier chargé de ce profil)**

Les coûts journaliers, salaires chargés, marges de sous-traitance, tarifs cloud, frais de licence, taxes, transports et devis de laboratoire ne figurent pas dans les sources validées. Ils sont donc **à chiffrer** avant de demander un budget ferme. Les plaquettes `04-references/Plaquettes_fictives/` sont fictives et non contractuelles; elles ne constituent pas des consultations fournisseurs.

## 2. Enveloppe de charge issue du Gantt

| Périmètre | Charge (j/h) | Statut |
|---|---:|---|
| Phases 1 à 5.10, préparation de D4 | 70,64 | Calculée à partir des charges de phase du Gantt; capacité réelle des personnes à confirmer. |
| Phase 6 — conception détaillée | 162,00 | Conditionnelle après D4 favorable. |
| Phase 7 — développement | 680,00 | Conditionnelle après D4 favorable. |
| Phase 8 — certification et industrialisation | 235,00 | Conditionnelle après D4 favorable. |
| Phase 9 — préparation commercialisation | 120,00 | Conditionnelle après D4 favorable. |
| Phases 1–9 | 1 267,64 | Total calculé; ne comprend pas le pilotage transversal. |
| Phase 10 — pilotage transversal | 150,00 | 0,5 ETP sur la fenêtre du Gantt. |
| **Total du Gantt** | **1 417,64** | Somme arithmétique des charges de phase; à revalider avec le classeur et la capacité effective. |

Ces chiffres sont des estimations de planification, pas des heures réalisées, des contrats de travail ou des coûts approuvés. Le Gantt prévoit 25 personnes selon la liste de ressources; la capacité, les disponibilités et la charge simultanée sont à confirmer. La réserve de 10 jours ouvrés de la tâche 9.4 n’ajoute pas de charge de travail; son utilisation requiert un arbitrage.

## 3. Dépenses ponctuelles

| Poste | Quantité / base | Estimation | Échéance / WBS | Source et statut |
|---|---|---:|---|---|
| Banc ESP32, sondes et alimentation basse tension | Configuration de démonstration : 2 cartes, 2 sondes, afficheur et protection; câblage/multimètre à confirmer selon stock. | **58–117 € indicatifs fictifs**, hors câblage, transport et taxes. | Avant D4, WBS 4.1 | Somme indicative de lignes du CSV fictif. À remplacer par prix réels datés; stock interne inconnu. |
| Développement électronique et mécanique | Schéma, PCB, boîtier, faisceau, essais. | À chiffrer sur définition de 6.4 et offres datées. | Après Go, WBS 6.4–7.4 | Pas de devis ni nomenclature validés. |
| Environnements de développement/cloud | 4 environnements indiqués dans la liste des ressources. | À chiffrer selon hébergeur, région, capacité, stockage, trafic, sauvegarde et durée. | Après Go, WBS 6.6 | Aucun fournisseur ni tarif retenu. |
| Recrutement et postes pour 9 développeurs/QA | 9 postes selon la liste des ressources; 8 semaines prévues à WBS 6.1. | À chiffrer par achats/RH; disponibilité interne à confirmer. | Après Go, WBS 6.1 | Hypothèse de planification, pas une commande. |
| Équipements de test et téléphones | Quantités et disponibilité à confirmer par inventaire. | À chiffrer après audit du stock. | Après Go, WBS 6.6–7.5 | Aucun achat confirmé. |
| Adaptation de ligne et outillage | 1 ligne et banc de test selon la liste des ressources. | À chiffrer après étude de fabricabilité. | Après Go, WBS 8.2 | Aucune offre ni décision d’investissement. |
| Composants présérie/série initiale | Volumes 100/1 000 mentionnés comme hypothèses de ressources. | À chiffrer sur nomenclature, MOQ, garanties et transport réels. | Après Go, WBS 8.3 | Hypothèses à valider; aucun achat. |
| Essais de conformité/certification | Campagne de laboratoire et configuration produit à définir. | À chiffrer par laboratoire compétent. | Après Go, WBS 8.1 | Applicabilité et programme d’essais à qualifier. |

### Note sur les 58–117 € du banc

Le sous-total est une addition d’exemples fictifs (2 cartes ESP32 : 28–44 €, 2 sondes : 10–18 €, écran : 8–25 €, alimentation/protection : 12–30 €). Il ne s’agit ni d’un devis ni d’un achat. Le stock, le câblage, le transport, les taxes, les coûts d’assemblage et le besoin réel doivent être vérifiés. Ne pas utiliser cette fourchette comme budget approuvé.

## 4. Dépenses récurrentes

| Poste | Base de calcul | Montant |
|---|---|---:|
| Cloud, stockage, journaux et sauvegardes | Environnements × durée × consommation (compute, stockage, trafic, sauvegarde). | À confirmer par prévision fournisseur et plafond de dépense. |
| Licences d’enquête, conception, CI/CD et support | Nombre de comptes × tarif × période; distinguer licences existantes et nouvelles. | À confirmer; le Gantt/liste présument certaines licences existantes. |
| Support et mises à jour après lancement | Parc, durée de support, pièces, retours et astreinte. | À chiffrer avant décision industrielle/commerciale. |

## 5. Synthèse par porte de décision

- **Avant D4 :** chiffrer uniquement les besoins nécessaires au dossier d’étude et au banc indépendant. Identifier ce qui est disponible en stock; obtenir l’accord de dépense avant tout achat. À ce jour, aucune enveloppe financière ferme n’est documentée.
- **Après D4 favorable :** les charges des phases 6–9 (1 197 j/h) et les coûts d’équipe, cloud, prototype, certification, industrialisation, production, support et commercialisation nécessitent une estimation détaillée, des offres réelles et une autorisation distincte.
- **Risque financier :** aucune marge de contingence monétaire n’est calculée. La réserve de planning WBS 9.4 n’est pas une réserve de coûts.

## 6. Contrôles et approbations requis

1. Confirmer les charges de chaque profil et les taux journaliers chargés avec RH/Finance.
2. Obtenir des consultations réelles et datées pour les achats et prestations; au moins une alternative pour les postes critiques.
3. Vérifier les coûts récurrents sur la durée de vie de service prévue.
4. Recalculer les totaux et scénarios bas/central/haut après réception des données.
5. Faire valider séparément l’enveloppe pré-D4 par le sponsor et l’investissement après D4 par l’instance compétente.

**Aucun achat, engagement fournisseur, certification, recrutement ou investissement n’est autorisé par cette proposition.**
