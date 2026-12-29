# Câblage de la variante XIAO ESP32C6

Ce câblage va avec la configuration de [`mod/firmware`](../firmware/README.md). **Il n'a pas encore été testé sur du matériel.**

Pièces, quantités et achats : [liste des pièces](liste-des-pieces.md)

Version à imprimer : [`cablage-xiao-esp32c6.pdf`](cablage-xiao-esp32c6.pdf)

## Broches

| XIAO | GPIO | Relié à |
|---|---|---|
| D0 | 0 | SEN66 broche 3 (SDA), avec 10 kΩ vers 3V3 |
| D1 | 1 | SEN66 broche 4 (SCL), avec 10 kΩ vers 3V3 |
| D2 | 2 | Barrette de LED, DIN, à travers 330 Ω |
| D3 | 21 | Écran DC |
| D4 | 22 | Écran RST |
| D5 | 23 | Écran BUSY |
| D8 | 19 | Écran DIN |
| D9 | 20 | Écran CS |
| D10 | 18 | Écran CLK |
| 3V3 | | SEN66 broche 1 (VDD) et écran VCC |
| 5V | | Barrette de LED, 5V, à travers la diode 1N4007 |
| GND | | SEN66 broche 2, écran et barrette de LED |

**Attention :** le SEN66 s'alimente en 3,3 V, jamais en 5 V. Repère les fils de son câble
par leur numéro de broche au multimètre, pas par leur couleur.
Un câble de SEN55 a les mêmes broches 1 à 4, mais le SEN55 s'alimente en 5 V : voir
[Câble du SEN66](liste-des-pieces.md#câble-du-sen66).

La barrette Adafruit 1426 a 8 LED : le programme allume les 6 premières. Soude les fils du côté
marqué DIN, pas DOUT. Son 5 V peut être marqué « 5VDC » ou « 4-7VDC ».

## Connecteurs

Quatre embases JST au pas de 2,54 mm, **toutes de taille différente** pour ne pas pouvoir les intervertir.
Les encoches sont tournées vers l'extérieur de la plaque. La broche 1 est toujours celle du haut
sur le plan, même si le connecteur porte un autre numéro.

| Connecteur | Trous | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| CN1, SEN66 | A11 à A15 | VDD 3,3 V | GND | SDA | SCL | vide | |
| CN2, écran | J2 à J7 | GND | VCC 3,3 V | CLK | CS | DIN | vide |
| CN3, écran | A4 à A7 | DC | RST | BUSY | vide | | |
| CN4, LED | J10 à J12 | DIN | GND | 5V | | | |

Sans connecteur, les fils peuvent aller dans les mêmes trous.

## Montage

La XIAO est démontable : elle s'enfiche dans deux barrettes femelles de 7 broches, en D1 à D7 et H1 à H7.

1. Souder les 12 fils isolés, à plat.
2. Souder les résistances et la diode.
3. Souder les barrettes mâles sous la XIAO, puis les barrettes femelles sur la plaque. Les garder emboîtées
   pendant la soudure pour qu'elles restent alignées.
4. Souder les connecteurs, puis les condensateurs.
5. Enficher la XIAO en dernier, USB en haut.

**La XIAO peut entrer à l'envers dans ses barrettes, ce qui peut l'abîmer** : repérer le côté USB sur la plaque.
Ne l'enficher et ne la retirer que hors tension.

La place est comptée : environ 0,4 mm calculé entre la barrette en H et CN2. Présenter les barrettes et les
connecteurs à blanc, prise de CN2 enfichée, avant de souder.

Avant de brancher un module, contrôler son câble broche par broche au multimètre.

## Schéma

![Schéma de câblage](cablage-schema.png)

## Plan de la plaque uPesy Mini (17 lignes)

![Implantation sur la plaque](cablage-plaque.png)
