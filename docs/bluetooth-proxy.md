# Proxy Bluetooth (surveillance uniquement)

**But :** lire le BMS dans Home Assistant avec l'intégration
[BMS BLE](https://github.com/patman15/BMS_BLE-HA), en particulier les tensions de cellules.

- Carte : Heltec WiFi LoRa 32 V2, placée juste au-dessus de la batterie. LoRa non utilisé.
- Configuration : [`esphome/heltec-btproxy-docan.yaml`](../esphome/heltec-btproxy-docan.yaml)
- BMS BLE : prise en charge Daren à partir de la version 2.18.0 (Home Assistant 2026.8 ou plus récent).
- L'API ESPHome de cette configuration **n'est pas chiffrée** (choix pour un réseau fermé).
  Tout client qui atteint l'API pourrait utiliser le proxy actif. Adaptez selon votre réseau.

## Mise à jour du 31/12/2026
- Essai de 48 h **validé**.
- BMS BLE passé en 3.0.0 le 29/12, puis [3.0.1](https://github.com/patman15/BMS_BLE-HA/releases/tag/3.0.1) (correctif de migration du capteur d'énergie `cycle_capacity`). Depuis la [3.0.0](https://github.com/patman15/BMS_BLE-HA/releases/tag/3.0.0), **Home Assistant 2026.12.2 ou plus récent** est requis. Lisez la note de compatibilité de cette version avant de mettre à jour.
- Les sondes de température sont maintenant des capteurs séparés (4 sondes de cellules, MOSFET, ambiante), désactivés par défaut.
- Les identifiants d'entités ont changé sur cette installation : contrôlez vos assistants « template » après la mise à jour.
- L'attribut `cell_voltages` du capteur d'écart existe toujours.

## Résultats au 01/12/2026 (11 h)
Compilé avec ESPHome 2026.11.1. Intégration BMS BLE 2.20.0, Home Assistant 2026.11.3.

| Point | Constat |
|---|---|
| Ajout dans BMS BLE | Réussi le 29/11 au soir |
| Cellules | 16 tensions (attribut `cell_voltages` du capteur d'écart) |
| Comparaison avec le CAN (29/11) | Somme des cellules 52,785 V, tension CAN 52,78 V ; SOC 43 % des deux côtés |
| Courant (30/11) | Même sens (charge positive). Moyennes horaires à environ 0,6 A près ; écarts ponctuels jusqu'à environ 11 A |
| Capacité | 329 Ah en Bluetooth contre 314 Ah en CAN : le CAN reste la référence |
| Températures | Le capteur « température » de BMS BLE moyenne 6 sondes, MOSFET et ambiante comprises : ce n'est pas la température des cellules |
| Proxy avec écran, depuis le 30/11 à 19 h 37 | Environ 15 h sans redémarrage ; une indisponibilité d'environ 16 s des capteurs du proxy dans HA, sans redémarrage |
| Signal Wi-Fi (depuis le 30/11 à 20 h) | Entre -60 et -49 dBm |
| Mémoire libre | Environ 108 Ko en moyenne, minimum 95 Ko |
| CAN pendant la même période | 1 module en ligne en continu ; aucune alarme à 11 h (historique des alarmes non relu) |
| Écart entre cellules (30/11 20 h au 01/12 11 h) | Moyennes horaires entre 3 et 31 mV ; pointe à 81 mV |

**Pas encore validé au 01/12 :** les 48 h complètes (validées depuis), et la reconnexion de l'application du téléphone après
désactivation de l'intégration. Tant que Home Assistant est connecté en Bluetooth, l'application
ne pourra probablement pas se connecter (non testé).

Ces essais portent sur une seule batterie. Ils ne prouvent pas la compatibilité d'un autre modèle ou firmware.

## Écran OLED
L'écran a 3 pages, que le bouton **PRG** (GPIO0) fait défiler :

| Page | Contenu | Source dans Home Assistant |
|---|---|---|
| 1 | `CHARGE`, `DECHARGE` ou `REPOS` (entre -20 et +20 W), puis watts et ampères **signés** : `+` quand la batterie se charge, `-` quand elle se décharge | GX (convention Victron) |
| 2 | Charge (SOC) et tension | BMS BLE |
| 3 | Cellules la plus haute et la plus basse, avec leur numéro, et l'écart | BMS BLE (entités `Highest/Lowest cell voltage`, désactivées par défaut) |

- **Appui court** (< 0,8 s) : page suivante, ou rallumage si l'écran est éteint.
- **Appui long** (1 à 5 s) : écran éteint ou rallumé.
- Le bouton RST redémarre la carte. Ne maintenez pas PRG enfoncé en branchant la carte (mode flashage).
- Les valeurs viennent de **Home Assistant par le Wi-Fi**. La page 1 ne dépend pas de l'intégration
  BMS BLE ; les pages 2 et 3 affichent `BMS INDISPONIBLE` si elle ne répond plus.
- Brochage V2 : SDA = GPIO4, SCL = GPIO15, reset = GPIO16.
- Gardez `frequency: 400kHz` sur le bus I2C. Temps de boucle relevé :

| Configuration | Temps de boucle |
|---|---|
| Sans écran | environ 18 à 23 ms |
| Écran, vitesse I2C par défaut | environ 245 ms |
| Écran, 400 kHz | environ 60 ms |

- `PAS DE DONNEES` s'affiche sans client API ou sans valeur. Une valeur figée à la source, ou un autre
  client API connecté sans Home Assistant, ne sont pas détectés.
- L'écran reste allumé en permanence : risque de marquage de l'OLED à long terme.
- La police Roboto est téléchargée à la compilation.

## Tests prévus (seuils choisis pour ce projet)
1. Proxy seul à son emplacement pendant 1 h : aucun redémarrage, Wi-Fi meilleur que -70 dBm.
2. Signal Bluetooth de la batterie, de préférence au-dessus de -75 dBm.
3. Ajout dans BMS BLE : connexion et données reçues.
4. 16 tensions de cellules.
5. Comparaison avec le CAN : tension, SOC, courant et son signe, cellules mini/maxi, températures, capacité.
6. 48 h sans redémarrage inexpliqué ni baisse continue de la mémoire libre.
7. Désactivation de l'intégration : l'application du téléphone doit se reconnecter.

**Arrêt immédiat** si le BMS disparaît du GX, si une alarme apparaît ou si le Bluetooth/Wi-Fi de la batterie plante.

L'intégration n'a pas de fonction de commande. La lecture demande très probablement
l'envoi de trames de requête au BMS.
