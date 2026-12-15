# Plan de test — banc d’essai Smart Fridge

**Périmètre :** tâche Gantt 4.1, preuve de concept indépendante ESP32/DS18B20.\
**État :** planifié; aucun essai n’est déclaré exécuté dans le dossier documentaire actuel.

## Préconditions de sécurité

- Montage déconnecté de tout appareil frigorifique et du secteur 230 V.
- Alimentation USB basse tension vérifiée; sonde câblée selon sa documentation et résistance pull-up documentée.
- Seuils et valeurs de démonstration nommés comme paramètres pédagogiques, non comme seuils de sécurité alimentaire.
- Aucun identifiant, secret, compte personnel ou donnée réelle de foyer dans la configuration/logs.
- HTTP/MQTT et stack de service doivent être consignés avant de figer les commandes de reproduction.

## Matrice de tests

| ID | Type | Scénario | Résultat attendu | Preuve | État |
|---|---|---|---|---|---|
| T01 | Fonctionnel | Démarrage avec sonde connectée. | ESP32 démarre et publie une mesure réelle avec unité et état valide. | Log série expurgé, mesure horodatée. | Non exécuté. |
| T02 | Fonctionnel | Mesure périodique en fonctionnement normal. | Valeur visible dans l’interface; état de fraîcheur visible. | Capture et journal de réception. | Non exécuté. |
| T03 | Fonctionnel | Valeur passe au-dessus du seuil configuré. | Alerte affichée/déclenchée une fois selon règle documentée. | Capture et événement horodaté. | Non exécuté. |
| T04 | Fonctionnel | Valeur revient sous le seuil. | Alerte repasse à l’état normal selon règle définie. | Journal avant/après. | Non exécuté. |
| T05 | Résilience | Wi-Fi ou transport indisponible. | Défaut/perte de fraîcheur visible; pas de faux état « à jour ». | Log perte et reconnexion. | Non exécuté. |
| T06 | Résilience | Reconnexion réseau après interruption. | Transmission reprend sans afficher silencieusement une ancienne mesure comme nouvelle. | Journal de reprise. | Non exécuté. |
| T07 | Gestion d’erreurs | Sonde débranchée ou lecture invalide. | Valeur rejetée et défaut signalé. | Log et capture. | Non exécuté. |
| T08 | Résilience | Redémarrage de l’ESP32/service de test. | Système reprend selon le comportement documenté; état de donnée périmée indiqué. | Séquence de redémarrage et log. | Non exécuté. |
| T09 | Intégration | Contrat message ESP32/service/interface. | Champs obligatoires valides; message invalide rejeté. | Échantillons anonymisés et résultat. | Non exécuté. |
| T10 | Sécurité élémentaire | Recherche de secrets dans configuration et dépôt du prototype. | Aucun secret en clair; configuration via valeurs d’exemple. | Revue statique et commande utilisée. | Non exécuté; code prototype absent à cette revue. |
| T11 | Démonstration | Rejouer l’installation et la séquence normale/alerte sur poste disponible. | Étapes reproductibles et résultat compréhensible par un évaluateur. | Procédure, versions, matériel, captures. | Non exécuté. |

## Données simulées

Les défauts ou cas limites peuvent être simulés si le matériel n’est pas disponible. Chaque fixture, log ou capture doit porter la mention « SIMULÉ ». Les tests T01/T02 ne sont pas satisfaits par une donnée simulée.

## Procédure et rapport de test

Avant la première exécution, figer le choix HTTP/MQTT, le matériel exact, le brochage, les versions du firmware/service/interface, le seuil de démonstration, l’intervalle de mesure et les commandes de lancement. Pour chaque exécution, conserver date, opérateur, préconditions, résultat observé, pass/fail, anomalie, correction et lien vers preuve. Les commandes de test seront ajoutées ici lorsqu’un code exécutable existe; aucune commande fictive n’est présentée comme déjà reproductible.

## Limites

Un banc à température ambiante ne démontre ni température réelle d’un réfrigérateur, ni précision métrologique certifiée, ni innocuité alimentaire, ni robustesse industrielle. La bêta utilisateur, l’intégration physique et les tests produit relèvent des phases conditionnelles après D4.
