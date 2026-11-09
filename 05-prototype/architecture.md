# Architecture technique — Banc d'essai

## Flux fonctionnel

DS18B20
  → ESP32
  → Wi-Fi
  → Transport applicatif (HTTP ou MQTT, à décider)
  → Application
  → Historique / visualisation
  → Comparaison à un seuil
  → Alerte

## Responsabilités

- DS18B20 : mesure de température.
- ESP32 : lecture, horodatage si disponible, contrôle de validité
  et transmission.
- Réseau : transport des données.
- Application : réception, visualisation, seuil configurable et alerte.

## Décision ouverte

Le choix entre HTTP et MQTT n'est pas encore validé.
Il devra être effectué selon la simplicité d'intégration, la fiabilité,
les compétences disponibles et le temps restant.

## Limites

Une mesure ponctuelle de température ambiante ne prouve pas la température
à cœur d'un aliment ni sa sécurité sanitaire.
Le banc d'essai ne valide pas un réfrigérateur réel.
