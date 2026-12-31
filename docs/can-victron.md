# Liaison CAN avec Venus OS

## Câblage et réglages
- Câble fabriqué à partir d'un câble RJ45. Côté batterie, d'après la documentation : broche 3 = GND, 4 = CANH, 5 = CANL.
  Vérifiez sur votre exemplaire. La terminaison 120 Ω n'a pas été vérifiée.
- Venus OS : profil BMS-Can 500 kbit/s. La liaison est apparue après un redémarrage de Venus.
- Batterie : protocole CAN2 = `500K_Victron` (protocole indiqué par Docan pour les Victron). Jusqu'à fin novembre 2026 : `500K PY20_SL13`.
  Avec `500K_Victron`, le champ « capacité » lu au CAN est la capacité **restante** ; avec l'ancien protocole, c'était la capacité nominale.
- Les 4 DIP sur OFF.
- Côté Venus, la batterie apparaît comme « YP07 16S200JC » depuis Venus OS 3.86 (« Pylontech battery » auparavant).
- Moniteur de batterie et BMS de contrôle : choisir explicitement cette batterie.

## Valeurs annoncées par le BMS (relevées le 27/11/2026, avec l'ancien protocole)
| Valeur | Relevé |
|---|---|
| CVL | 57,0 V |
| CCL / DCL | 200 A / 200 A |
| Tension de décharge minimale | 44,8 V |
| Capacité | 314 Ah |

Ce sont des relevés, pas des réglages conseillés. Sur cette installation, la tension de charge gérée
est plafonnée à 54,4 V dans le DVCC. Les seuils de charge à froid du BMS ne sont pas connus.

Des MPPT qui ne sont pas reliés directement au GX ne sont probablement pas pilotés par le BMS :
vérifiez leurs réglages propres.

## Incident : perte du BMS côté Victron (27/11/2026, avant le passage à `500K_Victron`)
Contexte : essai de liaison avec un PC sur la prise RS485, qui n'a répondu qu'avec le DIP 1 sur ON.

- Avec le DIP 1 sur ON, les données du BMS ont disparu côté Victron.
- Le retour du DIP sur OFF n'a pas suffi dans les minutes suivantes.
- Le protocole CAN2 a dû être remis sur `500K PY20_SL13`, et Venus a été redémarré.
  La part du DIP, du protocole et du redémarrage n'a pas été départagée.

Après toute manipulation : DIP sur OFF, contrôle du protocole CAN2 (`500K_Victron` aujourd'hui), contrôle du retour du BMS.
