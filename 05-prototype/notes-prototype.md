# Prototype — Notes de travail

## État actuel au 15/12/2026

- Périmètre de référence conservé : banc d’essai indépendant ESP32/DS18B20 à basse tension, sans intégration dans un réfrigérateur réel.
- Le Gantt V2.12 place l’étude technique et la preuve de concept en 4.1 (30/11–08/12/2026). Les prototypes physiques 7.4 sont conditionnels après D4 et doivent être distingués du banc.
- Les documents cadrent matériel, architecture, limites et scénarios de test; aucun résultat d’essai n’est consigné et aucun code exécutable n’a été identifié dans l’arborescence du dépôt consulté.
- Le transport HTTP/MQTT reste à arbitrer. Une décision doit être documentée avant de figer les commandes de test.

## Limites et sécurité

USB basse tension seulement; pas de 230 V, compresseur, circuit frigorifique, appareil réel ou promesse de sécurité alimentaire. Les valeurs simulées doivent être identifiées « SIMULÉ ». Les tests de conformité, cyber approfondie et bêta sont hors du banc de faisabilité et conditionnels à des autorisations ultérieures.

## Historique

### 2026-12-15 — Alignement sur le Gantt V2.12
- Travail proposé : préciser dans l’architecture et le plan de test la séparation entre banc 4.1 et prototypes physiques 7.4 après Go.
- Résultat : scénarios et preuves attendues décrits; aucune exécution technique n’est revendiquée.
- Livrables concernés : `perimetre-prototype.md`, `architecture.md`, `materiel.md`, `plan-de-test.md`.
- Références : Gantt V2.12, tâches 4.1, 6.4, 6.7, 7.4, 7.5, 7.6; critères `../06-validation/criteres-acceptation.md`.

## Prochaine étape

Confirmer le banc et le matériel réellement disponible, choisir HTTP ou MQTT, puis exécuter les tests avec versions et preuves consignées. Si aucun prototype exécutable n’est attendu avant D4, le confirmer par l’équipe et garder la preuve documentaire distincte d’une preuve physique.
