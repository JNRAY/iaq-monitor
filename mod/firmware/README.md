# Variante XIAO ESP32C6, sans PCB spécifique

Cette variante du capteur de qualité d'air [iaq-monitor](https://github.com/sb-ocr/iaq-monitor)
de Salim Benbouziyane remplace le PCB d'origine par une carte Seeed XIAO ESP32C6
et des modules du commerce, câblés sur une petite plaque à souder uPesy de 17 lignes.

## État au 29 décembre 2026

- [x] Le programme compile avec ESPHome 2026.11.2 et tient dans les 4 Mo de la XIAO.
- [x] Il est installé sur la carte, reliée au Wi-Fi et à Home Assistant.
- [ ] Le SEN66, l'écran et les LED ne sont pas encore branchés : **le câblage n'est pas testé**.
- [ ] Le boîtier d'origine n'est pas encore adapté.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`aq-monitor-xiao.yaml`](aq-monitor-xiao.yaml) | Configuration ESPHome |
| [`Inter-Bold.ttf`](Inter-Bold.ttf) | Police de l'écran, à placer à côté de la configuration |
| [`secrets.example.yaml`](secrets.example.yaml) | Modèle pour le Wi-Fi et la clé API |
| [`cablage-xiao-esp32c6.pdf`](cablage-xiao-esp32c6.pdf) | Schéma et implantation, à imprimer |

## Matériel

- Seeed XIAO ESP32C6
- Capteur Sensirion SEN66 et câble JST-GH 6 broches au pas de 1,25 mm
- Écran Waveshare 3,7" e-Paper HAT, noir et blanc (pas la version « (G) » en couleur)
- 6 LED WS2812B 5 V
- 2 résistances de 10 kΩ, 1 résistance de 330 Ω, 1 diode 1N4007
- 2 condensateurs de 100 µF (10 V ou plus)
- Plaque uPesy de 17 lignes et fil isolé

## Câblage

| XIAO | GPIO | Relié à |
|---|---|---|
| D0 | 0 | SEN66 broche 3 (SDA), avec 10 kΩ vers 3V3 |
| D1 | 1 | SEN66 broche 4 (SCL), avec 10 kΩ vers 3V3 |
| D2 | 2 | Entrée DIN des LED, à travers 330 Ω |
| D3 | 21 | Écran DC |
| D4 | 22 | Écran RST |
| D5 | 23 | Écran BUSY |
| D8 | 19 | Écran DIN |
| D9 | 20 | Écran CS |
| D10 | 18 | Écran CLK |
| 3V3 | | SEN66 broche 1 (VDD) et écran VCC |
| 5V | | LED 5 V, à travers la diode 1N4007 |
| GND | | SEN66 broche 2, écran et LED |

**Attention :** le SEN66 s'alimente en 3,3 V, jamais en 5 V. Repère les fils de son câble
par leur numéro de broche au multimètre, pas par leur couleur.

![Schéma de câblage](cablage-schema.png)

![Implantation sur la plaque](cablage-plaque.png)

## Installation

1. Copie `aq-monitor-xiao.yaml` et `Inter-Bold.ttf` dans ton dossier ESPHome.
2. Copie `secrets.example.yaml` dans le même dossier sous le nom `secrets.yaml`, puis mets
   tes valeurs. Si tu as déjà un `secrets.yaml`, ajoutes-y seulement les lignes manquantes.
3. Branche la XIAO en USB et lance l'installation depuis ESPHome Device Builder.
   Les mises à jour suivantes peuvent se faire par Wi-Fi.
4. Dans Home Assistant, ajoute l'intégration ESPHome avec l'adresse de la carte,
   le port `6053` et ta clé `api_key`.

ESPHome télécharge les composants `epaper_spi`, `air_monitor_ui` et `air_quality` depuis
le dépôt d'origine : il faut donc Internet pour compiler.

Tant que l'écran n'est pas branché, le message `Refresh BUSY high was not observed` est normal.

## Différences avec le programme d'origine

- Carte XIAO ESP32C6 avec 4 Mo de mémoire au lieu de 8.
- SDA et SCL sur GPIO0 et GPIO1, LED sur GPIO2. Les broches de l'écran sont inchangées.
- Antenne interne de la XIAO sélectionnée (GPIO3 et GPIO14 à l'état bas).
- Police Inter Bold en fichier local, sans téléchargement depuis Google Fonts.
- Clé API lue dans `secrets.yaml`.

## Licences

Le projet d'origine et cette variante sont sous licence
[CC BY-NC-SA 4.0](http://creativecommons.org/licenses/by-nc-sa/4.0/).
La police Inter est sous licence SIL Open Font License 1.1, voir [`Inter-LICENSE.txt`](Inter-LICENSE.txt).
