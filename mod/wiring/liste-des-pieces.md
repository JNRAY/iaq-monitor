# Liste des pièces

Pièces de la variante XIAO ESP32C6. Les emplacements renvoient au
[plan de la plaque](README.md#plan-de-la-plaque-upesy-mini-17-lignes).
Prix relevés le 29 décembre 2026, hors port : ils peuvent changer. Les prix en dollars viennent
du site américain de Mouser : colle la référence dans mouser.fr pour voir le prix en euros.

## Pièces principales

| Qté | Pièce | Détail | Prix relevé |
|---|---|---|---|
| 1 | [Seeed XIAO ESP32C6](https://www.gotronic.fr/art-carte-xiao-esp32c6-38917.htm) | Barrettes à souder incluses | 6,50 € |
| 1 | [**Plaque uPesy Mini**](https://www.upesy.com/products/upesy-protoboard-breadboard-mini) (« uPesy Solderable Breadboard, Mini ») | Plaque à souder de 17 lignes et 170 trous, 51 × 38 × 1,6 mm, trous de fixation M2. Porte la XIAO et les petits composants. [Documentation](https://www.upesy.com/blogs/tutorials/upesy-protoboards-documentation-version-latest) | 9,99 € le lot de 10 |
| 1 | [Sensirion SEN66](https://www.mouser.es/en/ProductDetail/Sensirion/SEN66-SIN-T?qs=efUn273yAhdgABVMGP9Llw%3D%3D) | Référence SEN66-SIN-T | 55,08 € (TVA à vérifier) |
| 1 | [**Câble du SEN66 : JST-GH 6 broches, 100 mm**](https://opencircuit.shop/product/jst-gh-1.25mm-pitch-6-pin-cable-100mm-long) | Référence Adafruit 5754, pas de 1,25 mm. Garder un connecteur pour le capteur, couper l'autre et souder 4 fils sur la plaque (broches 1 à 4). Isoler les fils 5 et 6 | 4,50 € (stock à vérifier) |
| 1 | [Écran Waveshare 3,7" e-Paper HAT](https://opencircuit.shop/product/3.7inch-e-paper-e-ink-display-hat-raspberry-pi) | 480 × 280, noir et blanc, version HAT avec son câble 8 fils. Ne pas prendre la version « (G) » en couleur ni l'écran nu sans carte | 43,75 € |
| 1 | [Barrette de LED Adafruit 1426, NeoPixel Stick](https://www.mouser.com/ProductDetail/Adafruit/1426?qs=GURawfaeGuCyJzBXJgG/Lg%3D%3D) | 8 LED RGB 5 V, 51 × 10 mm. Le programme allume les 6 premières. Souder les fils du côté marqué DIN, pas DOUT. Ne pas prendre la version RGBW | 5,95 $ |

## Petits composants

| Qté | Pièce | Emplacement | Rôle | Prix relevé |
|---|---|---|---|---|
| 2 | [Résistance 10 kΩ, YAGEO MFR-25FRF52-10K](https://www.mouser.com/en/ProductDetail/YAGEO/MFR-25FRF52-10K?qs=5furm%2FeQHzSFNehIjUjbug%3D%3D) | C1 à C9, A2 à A10 | Tirage au 3,3 V de SDA et SCL | environ 0,10 $ pièce |
| 1 | [Résistance 330 Ω, YAGEO MFR-25FRF52-330R](https://www.mouser.com/en/ProductDetail/YAGEO/MFR-25FRF52-330R?qs=oAGoVhmvjhxv5KjCXy24Qg%3D%3D) | C14 à C17 | Protection de l'entrée des LED | environ 0,10 $ |
| 1 | [Diode 1N4007, onsemi 1N4007RLG](https://www.mouser.com/ProductDetail/onsemi/1N4007RLG?qs=y2kkmE52mdNdleuoURVocQ%3D%3D) | H12 à H16, trait côté H16 | Abaisse un peu la tension des LED, pour qu'elles lisent bien le signal 3,3 V | environ 0,24 $ |
| 2 | [Condensateur 100 µF 16 V, Panasonic EEU-FC1C101](https://www.mouser.com/en/ProductDetail/Panasonic-Industry/EEU-FC1C101?qs=GthJePliqcHI6kDPx1urtQ%3D%3D) | + en E10 et − en F10 ; + en G16 et − en G17 | Le premier absorbe les pointes de courant du SEN66, le second stabilise l'alimentation des LED | 0,46 $ pièce |

La bande claire du condensateur indique le −. Pour celui de E10-F10, écarter les pattes de 2,5 à 7,6 mm.
Prévoir une ou deux pièces de plus de chaque.

## Montage et alimentation

| Qté | Pièce | Détail | Prix relevé |
|---|---|---|---|
| 1 | Barrette mâle 8 broches, pas de 2,54 mm | Facultative : pour rendre le câble de l'écran débranchable, si son extrémité libre est en Dupont femelle. Sinon, souder les fils directement | non relevé |
| 1 | Fil isolé fin (environ 1 m) | 7 liaisons sur la plaque et 3 fils vers les LED | non relevé |
| 1 | Gaine thermorétractable fine | Isole les fils 5 et 6 du SEN66 et les soudures des LED | non relevé |
| 1 | Câble USB-C | Doit transmettre les données, pas seulement charger | non relevé |
| 1 | Chargeur USB 5 V, 1 A ou plus | Alimente le capteur une fois installé | non relevé |

## Outillage

Fer à souder et étain, pince coupante, pince à dénuder et multimètre.

Les pièces du boîtier seront ajoutées quand il sera adapté.
