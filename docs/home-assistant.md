# Home Assistant (surveillance uniquement)

Aucune automation n'utilise les valeurs Bluetooth.

## Les 16 tensions de cellules
BMS BLE fournit les cellules dans l'attribut `cell_voltages` du capteur d'écart.
Ici, 16 assistants « Template > Capteur » ont été créés, un par cellule.
Remplacez `sensor.VOTRE_BMS_delta_cell_voltage` par votre entité.

| Champ | Valeur |
|---|---|
| Nom | `Docan cellule 01` (jusqu'à 16) |
| Unité / classe / classe d'état | `V` / tension / mesure |

État (index `0` pour la cellule 01, jusqu'à `15` pour la cellule 16) :
```jinja
{{ state_attr('sensor.VOTRE_BMS_delta_cell_voltage', 'cell_voltages')[0] }}
```
Disponibilité :
```jinja
{% set c = state_attr('sensor.VOTRE_BMS_delta_cell_voltage', 'cell_voltages') %}{{ c is not none and c | length == 16 }}
```
Quand l'intégration est désactivée, ces capteurs passent en « indisponible » (constaté).
La numérotation suit l'ordre de la liste ; sa correspondance avec les cellules physiques n'est pas vérifiée.

## Températures
Depuis BMS BLE 3.0.0, l'intégration fournit un capteur par sonde (4 sondes de cellules, MOSFET, ambiante), désactivés par défaut.
Activez-les dans Home Assistant : des assistants « template » ne sont plus nécessaires pour les températures.

## Carte
Carte personnalisée [jk-bms-card](https://github.com/Pho3niX90/jk-bms-card) (v1.2.24), disposition `core-reactor` :
[`home-assistant/jk-bms-card.yaml`](../home-assistant/jk-bms-card.yaml).

- Les libellés « Charge » et « Décharge » sont imposés avec card_mod (à installer aussi).
- Les capteurs `sensor.docan_temperature_*`, `docan_tension_moyenne_cellules`, `docan_puissance_*` et
  `docan_capacite_restante_calculee` sont des capteurs template personnels : leurs définitions ne sont pas
  publiées ici. La capacité restante est une estimation (SOC x capacité).
- Dans cette configuration, le champ « Cap. Cycle » reste vide et la carte n'affiche pas les alarmes du BMS.
- Une relecture du code source de la version 1.2.24 n'a trouvé aucun appel de service. Boutons et résistances
  sont masqués. Cette relecture ne vaut pas pour les autres versions.

Les entités `sensor.pylontech_battery_id_512_*` et `sensor.gx_device_*` dépendent de votre intégration Victron :
leurs noms peuvent différer chez vous.
