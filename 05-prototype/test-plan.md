# Plan de test — Banc d'essai

| ID | Scénario | Résultat attendu |
|---|---|---|
| T01 | Lecture normale | Une température réelle exploitable est reçue |
| T02 | Dépassement du seuil | Une alerte est déclenchée |
| T03 | Retour sous le seuil | L'état d'alerte revient à la normale selon la règle définie |
| T04 | Perte Wi-Fi | La perte de transmission est détectée ou signalée |
| T05 | Redémarrage ESP32 | Le système reprend son fonctionnement |
| T06 | Sonde absente ou invalide | La mesure est rejetée et l'erreur signalée |

## Preuves à conserver

- Photo du montage.
- Version du code et configuration utilisée.
- Exemple de mesure réelle horodatée.
- Capture de visualisation.
- Preuve d'alerte.
- Résultats des scénarios et anomalies observées.

Les résultats ne doivent être déclarés réussis qu'après exécution.
