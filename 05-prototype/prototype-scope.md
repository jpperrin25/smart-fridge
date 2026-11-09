# Prototype technique — Périmètre validé

**Date de décision : 09/11/2026**

## Nature

Le prototype est un banc d'essai technique indépendant.
Il ne s'agit ni d'un réfrigérateur connecté fonctionnel ni d'une
installation dans un appareil réel.

## Objectif

Démontrer une chaîne technique élémentaire :
1. Mesurer une température réelle.
2. Transmettre la mesure.
3. La visualiser dans une application.
4. Déclencher une alerte lorsqu'un seuil configurable est franchi.

## Architecture de référence

Sonde DS18B20 → ESP32 → Wi-Fi → application → visualisation et alerte.

Le transport HTTP ou MQTT reste à arbitrer.

## Matériel de référence

- ESP32 DevKit
- Sonde DS18B20
- Résistance 4,7 kΩ
- Breadboard et fils Dupont
- Alimentation USB basse tension
- LED ou buzzer recommandé
- Écran OLED facultatif

Budget matériel indicatif : 25 à 60 €, à vérifier selon le matériel
déjà disponible et les prix réellement constatés.

## Hors périmètre

- Installation dans un vrai réfrigérateur.
- Contrôle du compresseur ou du circuit frigorifique.
- Alimentation secteur 230 V.
- Validation de la conservation des aliments.
- Industrialisation ou produit commercial.

## Critères de réussite

- Mesure réelle exploitable.
- Transmission effective.
- Visualisation de la mesure.
- Alerte au franchissement du seuil.
- Démonstration reproductible et documentée.

Les tests doivent couvrir lecture normale, dépassement de seuil, retour
sous le seuil, perte Wi-Fi, redémarrage ESP32 et sonde absente ou invalide.

Les données simulées sont autorisées pour les cas limites, mais doivent
être identifiées comme simulées.
