# Prototype — Notes de travail

## 2026-11-09 — Périmètre validé

- Décision : banc d'essai indépendant, sans vrai réfrigérateur.
- Chaîne : DS18B20 → ESP32 → Wi-Fi → application → visualisation et alerte.
- Matériel de référence : ESP32 DevKit, DS18B20, résistance 4,7 kΩ,
  breadboard, câbles et USB basse tension.
- LED ou buzzer recommandé ; OLED facultatif.
- HTTP/MQTT reste à décider.
- Budget indicatif : 25–60 €, à confirmer.
- Hors périmètre : circuit frigorifique, secteur 230 V, innocuité alimentaire,
  installation réelle et industrialisation.
- Tests prévus : lecture, seuil, récupération, Wi-Fi, redémarrage et sonde
  absente/invalide.

## Estimation de charge — hypothèse de planification

- DEV-01 : 20 h.
- DEV-02 : 12 h.
- OPS-01 : 8 h.
- Total : 40 h.
- Réserve recommandée : 6 à 8 h (15–20 %).

Ces durées sont des estimations de planification, pas des temps mesurés.
