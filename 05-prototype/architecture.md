# Architecture — banc d’essai Smart Fridge

**Version de travail :** alignée sur le cadrage et le Gantt V2.12 au 15/12/2026.\
**Statut :** architecture de banc de faisabilité; transport applicatif non arbitré.

## Objectif et limites

Le banc de la tâche 4.1 explore une chaîne élémentaire de mesure réelle, transmission, visualisation et alerte. Il est indépendant d’un réfrigérateur et n’est pas le prototype physique industriel des tâches 7.4 et suivantes. Les phases 6–9 demeurent conditionnelles à D4.

## Vue logique

```text
DS18B20 → ESP32 → Wi-Fi → transport (HTTP ou MQTT, à décider) → service de test → interface de visualisation → seuil configurable → alerte
```

Une liaison locale ou environnement de test est privilégiée pour la preuve de concept; toute donnée simulée est marquée comme telle. Aucun secret ou identifiant ne doit être écrit dans le code ou les captures.

## Responsabilités

| Composant | Responsabilité | Vérification |
|---|---|---|
| DS18B20 | Mesure température ambiante du banc. | Sonde présente, valeur dans plage attendue, valeur invalide rejetée. |
| ESP32 | Lire la sonde, vérifier validité, émettre une donnée et indiquer les erreurs. | Test de lecture, débranchement, redémarrage. |
| Wi-Fi / transport | Acheminer les mesures au service; HTTP/MQTT reste une décision ouverte. | Test de perte/reprise; documentation de la configuration sans secret. |
| Service de test | Réceptionner et exposer la dernière mesure avec état/horodatage si disponible. | Contrat de message et validation de schéma. |
| Interface | Afficher valeur, état de fraîcheur et état d’alerte. | Capture et essai fonctionnel. |
| Alerte | Comparer au seuil choisi et signaler le franchissement/le retour. | Tests seuil et hystérésis si définie. |

## Données minimales

La mesure comprend au minimum une valeur numérique, unité explicitée, identifiant non personnel de capteur, état de validité et date/heure de réception. Ne pas collecter d’image, compte utilisateur ou donnée de foyer dans ce banc. La politique de fraîcheur et les seuils sont des paramètres de démonstration; ils ne constituent pas une exigence de sécurité alimentaire.

## Décisions ouvertes

- HTTP ou MQTT; arbitrage documenté selon simplicité, reprise réseau, compétences et temps disponible.
- Interface et technologie de service à confirmer selon les ressources effectivement disponibles.
- Règle de seuil, unité, rafraîchissement et retour à l’état normal à définir avant test.
- Instrument de référence et tolérance à choisir; aucune précision certifiée n’est présumée.

## Sécurité et limites

Alimentation USB basse tension seulement; pas de connexion 230 V, compresseur, circuit frigorifique ni appareil réel. Aucun test de conformité produit, cybersécurité approfondie, validation de conservation ou mesure à cœur d’aliment n’est couvert. En cas de capteur absent, valeur invalide ou transmission interrompue, l’interface doit afficher un défaut ou une donnée périmée plutôt que la présenter comme actuelle.
