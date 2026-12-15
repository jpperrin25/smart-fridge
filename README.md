# Smart Fridge — Epitech

## Objet

Étude de cadrage, désirabilité, viabilité et faisabilité d’un réfrigérateur connecté pour l’entreprise pédagogique FroidNova Électroménager. Le projet prépare une décision humaine Go/No-Go; il ne vise pas la fabrication d’un réfrigérateur dans le périmètre actuel.

Une preuve de concept est documentée sur un banc indépendant ESP32/DS18B20 pour examiner mesure, transmission, affichage et alerte. Elle n’est pas une validation d’un appareil frigorifique, de la sécurité alimentaire, d’une conformité ou d’un produit industriel.

## Arborescence

| Dossier | Contenu |
|---|---|
| `01-cadrage/` | Document de cadrage, plan de recherche, feuille de route. |
| `02-plan-de-management/` | PMP maître, Gantt, profils, ressources, budget et risques. |
| `03-communication/` | Supports de communication interne et exécutive; modèles non envoyés. |
| `04-references/` | Sources, dossier de cadrage et plaquettes pédagogiques fictives. |
| `05-prototype/` | Périmètre, matériel, architecture, plan de test et notes du banc. |
| `06-validation/` | Critères d’acceptation, journal des décisions et revue finale. |

## Documents de référence

- [`02-plan-de-management/gantt.xlsx`](02-plan-de-management/gantt.xlsx) — Gantt version 2.12 daté du 15/12/2026, fin planifiée le 17/12/2027 et D4 le 18/12/2026.
- [`04-references/Smart_Fridge_Epitech_Cadrage_Complet_V1.pdf`](04-references/Smart_Fridge_Epitech_Cadrage_Complet_V1.pdf) — document de référence fourni.
- [`04-references/sources.md`](04-references/sources.md) — sources de recherche.
- `04-references/Plaquettes_fictives/` — supports fictifs, non contractuels; aucun prix n’est un devis.

## Sources de suivi

Notion conserve spécifications et décisions durables; Linear suit tâches, responsables, états et échéances; le classeur Gantt présente calendrier, charges et dépendances; Git versionne les documents. Les sources ne remplacent pas les unes les autres.

## Planning et décision

Le Gantt comporte 54 tâches WBS en dix phases. Le total de charge planifiée est 1 417,64 j/h; disponibilité, affectations et tarifs restent à confirmer. Les phases 6–9 sont conditionnelles à D4. Le statut et les preuves sont dans Linear; les approbations humaines sont inscrites dans le [`journal des décisions`](06-validation/journal-des-decisions.md).

## Prototype

Montage indépendant alimenté en USB basse tension seulement. Aucun raccordement à un appareil réel, au circuit froid, au compresseur ou au secteur 230 V. HTTP/MQTT reste à arbitrer. Les tests ne sont déclarés réussis qu’après exécution documentée.

## État documentaire

La version des documents en revue distingue fait, hypothèse, estimation, proposition et décision validée. Les recherches et essais non exécutés ne sont pas présentés comme des résultats. Les détails d’écarts et d’actions sont dans [`06-validation/revue-finale.md`](06-validation/revue-finale.md).
