# Proxy Bluetooth (surveillance uniquement)

**But :** lire le BMS dans Home Assistant avec l'intégration
[BMS BLE](https://github.com/patman15/BMS_BLE-HA), en particulier les tensions de cellules.

- Carte : Heltec WiFi LoRa 32 V2. LoRa et écran non utilisés à ce stade.
- Configuration : [`esphome/heltec-btproxy-docan.yaml`](../esphome/heltec-btproxy-docan.yaml)
- BMS BLE : prise en charge Daren à partir de la version 2.18.0 (Home Assistant 2026.8 ou plus récent).
- L'API ESPHome de cette configuration **n'est pas chiffrée** (choix pour un réseau fermé).
  Tout client qui atteint l'API pourrait utiliser le proxy actif. Adaptez selon votre réseau.

## État au 29/11/2026
Firmware compilé avec ESPHome 2026.11.1 et flashé : démarrage et connexion Wi-Fi réussis.
Réception de la batterie par ce proxy, connexion et lecture : **pas encore testées**.
Compatibilité de BMS BLE avec cette batterie : non prouvée.

## Tests prévus (seuils choisis pour ce projet)
1. Proxy seul à son emplacement pendant 1 h : aucun redémarrage, Wi-Fi meilleur que -70 dBm.
2. Signal Bluetooth de la batterie, de préférence au-dessus de -75 dBm.
3. Ajout dans BMS BLE : connexion et données reçues.
4. 16 tensions de cellules (attribut `cell_voltages` du capteur d'écart, si disponible).
5. Comparaison avec le CAN : tension, SOC, courant et son signe, cellules mini/maxi, températures, capacité.
6. 48 h sans redémarrage inexpliqué ni baisse continue de la mémoire libre.
7. Désactivation de l'intégration : l'application du téléphone doit se reconnecter.

**Arrêt immédiat** si le BMS disparaît du GX, si une alarme apparaît ou si le Bluetooth/Wi-Fi de la batterie plante.

L'intégration n'a pas de fonction de commande. La lecture demande très probablement
l'envoi de trames de requête au BMS.
