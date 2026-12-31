# Docan_Noon
Tout ce qui touche à la batterie Docan DO-NOON (2026).

> Retour d'expérience sur **une** installation, sans garantie. Ce ne sont pas des préconisations
> de Docan ni de Victron. Vérifiez avec votre documentation avant de câbler ou de régler quoi que ce soit.

## Matériel
| Élément | Détail |
|---|---|
| Batterie | Docan DO-NOON, LFP 16S, 51,2 V ; 314 Ah annoncés par le BMS en CAN |
| BMS | Daren (firmware relevé : `DR-YP07-16S200JC35-V1.0.7-T1`) |
| GX | Raspberry Pi 4, Venus OS 3.86 (mis à jour le 02/12/2026) |
| Adaptateur CAN | DSD TECH SH-C30G (USB-CAN isolé) |
| Onduleur | Victron MultiPlus-II 48/3000 |

## Application smartphone (Android)
**Sur Android, il faut absolument utiliser l'application BMS Insight** (retour d'expérience sur cette installation).
Fichier et empreinte : [app/](app/README.md).

## État au 31/12/2026
| Sujet | État |
|---|---|
| Liaison CAN avec Venus OS | Fonctionne : [détails](docs/can-victron.md) |
| Proxy Bluetooth ESPHome (Heltec V2) | Fonctionne : [détails](docs/bluetooth-proxy.md) |
| Lecture du BMS en Bluetooth dans Home Assistant | Fonctionne, 16 tensions de cellules lues ; essai de 48 h validé |
| Écran du Heltec (W et A) | Fonctionne : [détails](docs/bluetooth-proxy.md#écran-oled) |
| Cellules et carte dans Home Assistant | [détails](docs/home-assistant.md) |

**Règle :** le CAN est la seule source pour le pilotage et la sécurité. Le Bluetooth ne sert qu'à la surveillance.
Rien n'est écrit dans le BMS.
