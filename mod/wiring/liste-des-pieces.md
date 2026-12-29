# Liste des pièces

Pièces de la variante XIAO ESP32C6. Les emplacements renvoient au
[plan de la plaque](README.md#plan-de-la-plaque-upesy-mini-17-lignes).

- **Besoin** : quantité utilisée par le montage. **Acheté** : quantité commandée le 29 décembre 2026.
- Prix unitaires payés, sauf pour les pièces déjà disponibles. Mouser : hors taxes. OpenELAB : TTC.

## Pièces principales

| Pièce | Besoin | Acheté | Prix unitaire | Détail |
|---|---|---|---|---|
| [Seeed XIAO ESP32C6](https://www.gotronic.fr/art-carte-xiao-esp32c6-38917.htm) | 1 | déjà disponible | 6,50 € TTC (GoTronic, relevé) | Barrettes à souder incluses |
| [Plaque uPesy Mini](https://www.upesy.com/products/upesy-protoboard-breadboard-mini) | 1 | déjà disponible | 9,99 € le lot de 10 (relevé) | Plaque à souder de 17 lignes et 170 trous, 51 × 38 × 1,6 mm, trous de fixation M2. [Documentation](https://www.upesy.com/blogs/tutorials/upesy-protoboards-documentation-version-latest) |
| [Capteur Sensirion SEN66-SIN-T](https://www.mouser.es/en/ProductDetail/Sensirion/SEN66-SIN-T?qs=efUn273yAhdgABVMGP9Llw%3D%3D) | 1 | 1 | 55,08 € HT | CO₂, particules, COV, NOx, température et humidité |
| Câble du SEN66, JST-GH 6 broches au pas de 1,25 mm | 1 | déjà disponible | | À fabriquer, voir ci-dessous. Tout fait : [Adafruit 5754](https://opencircuit.shop/product/jst-gh-1.25mm-pitch-6-pin-cable-100mm-long) |
| [Écran Waveshare 3,7" e-Paper HAT, Waveshare-18057](https://openelab.io/fr/products/waveshare-7inch-e-paper-display) | 1 | 1 | 37,06 € TTC | 480 × 280, noir et blanc. Ne pas prendre la version « (G) » en couleur ni l'écran nu sans carte. Autre source : [Opencircuit](https://opencircuit.shop/product/3.7inch-e-paper-e-ink-display-hat-raspberry-pi) |
| [Barrette de LED Adafruit 1426, NeoPixel Stick](https://www.mouser.com/ProductDetail/Adafruit/1426?qs=GURawfaeGuCyJzBXJgG/Lg%3D%3D) | 1 | 1 | 5,28 € HT | 8 LED RGB 5 V, 51 × 10 mm. Le programme allume les 6 premières. Souder les fils du côté marqué DIN, pas DOUT |

## Petits composants

| Pièce | Besoin | Acheté | Prix unitaire | Emplacement | Rôle |
|---|---|---|---|---|---|
| [Résistance 10 kΩ, YAGEO MFR-25FRF52-10K](https://www.mouser.com/en/ProductDetail/YAGEO/MFR-25FRF52-10K?qs=5furm%2FeQHzSFNehIjUjbug%3D%3D) | 2 | 10 | 0,037 € HT | E13 à F13, E14 à F14 | Tirage au 3,3 V de SDA et SCL |
| [Résistance 330 Ω, YAGEO MFR-25FRF52-330R](https://www.mouser.com/en/ProductDetail/YAGEO/MFR-25FRF52-330R?qs=oAGoVhmvjhxv5KjCXy24Qg%3D%3D) | 1 | 10 | 0,037 € HT | E10 à F10 | Protection de l'entrée des LED |
| [Diode 1N4007, onsemi 1N4007RLG](https://www.mouser.com/ProductDetail/onsemi/1N4007RLG?qs=y2kkmE52mdNdleuoURVocQ%3D%3D) | 1 | 10 | 0,093 € HT | H8 à H12, trait côté H12 | Abaisse un peu la tension des LED, pour qu'elles lisent bien le signal 3,3 V |
| [Condensateur 100 µF 16 V, Panasonic EEU-FC1C101](https://www.mouser.com/en/ProductDetail/Panasonic-Industry/EEU-FC1C101?qs=GthJePliqcHI6kDPx1urtQ%3D%3D) | 2 | 20 | 0,27 € HT | + en J14 et − en J15 ; + en G17 et − en G16 | Le premier absorbe les pointes de courant du SEN66, le second stabilise l'alimentation des LED |

La bande claire du condensateur indique le −.

## Montage et alimentation

| Pièce | Besoin | Acheté | Prix unitaire | Détail |
|---|---|---|---|---|
| [Nappe 6 fils de couleur, 28 AWG, 4,5 m, SparkFun CAB-10646](https://www.mouser.com/ProductDetail/SparkFun/CAB-10646/?qs=WyAARYrbSna9JSJubALqcA%3D%3D) | environ 1 m | 2 | 4,00 € HT | Fils à séparer : 12 liaisons sur la plaque, câble des LED et câble du SEN66 |
| Connecteurs JST au pas de 2,54 mm (embase, boîtier et contacts) : 3, 4, 5 et 6 broches | 1 de chaque | déjà disponible | | Embases droites sur la plaque, voir [Connecteurs](README.md#connecteurs) |
| Barrette femelle 7 broches, pas de 2,54 mm | 2 | déjà disponible | | Sur la plaque, en D1 à D7 et H1 à H7. Rend la XIAO démontable |
| Barrette mâle 7 broches, pas de 2,54 mm | 2 | déjà disponible | | Sous la XIAO, fournie avec la carte chez GoTronic |
| Gaine thermorétractable fine | 1 | | | Isole les fils inutilisés du SEN66 et les soudures des LED |
| Câble USB-C | 1 | | | Doit transmettre les données, pas seulement charger |
| Chargeur USB 5 V, 1 A ou plus | 1 | | | Alimente le capteur une fois installé |

## Total des achats

| Fournisseur | Total TTC | Détail |
|---|---|---|
| Mouser | 90,52 € | 75,43 € HT, port gratuit |
| OpenELAB | 45,01 € | 37,06 € et 7,95 € de port |
| **Ensemble** | **135,53 €** | Pièces de réserve comprises |

## Câble du SEN66

| Broche du SEN66 | Signal | Connecteur CN1 |
|---|---|---|
| 1 | VDD, **3,3 V** | 1 (A11) |
| 2 | GND | 2 (A12) |
| 3 | SDA | 3 (A13) |
| 4 | SCL | 4 (A14) |
| 5 | GND, relié à la broche 2 dans le capteur | 5, laisser vide |
| 6 | VDD, relié à la broche 1 dans le capteur | pas de place prévue |

Ne mettre que 4 fils, broches 1 à 4. Un câble de SEN55 a les mêmes broches 1 à 4 et le même connecteur, mais **le SEN55 s'alimente en 5 V
et le SEN66 en 3,3 V**. Avant de réutiliser un câble de SEN55, vérifier que son fil 1 ne va plus au 5 V.
La broche 6, inutilisée sur le SEN55, porte le 3,3 V sur le SEN66 : elle ne doit toucher ni GND ni un autre fil.

## Outillage

Fer à souder et étain, pince coupante, pince à dénuder et multimètre.

Les pièces du boîtier seront ajoutées quand il sera adapté.
