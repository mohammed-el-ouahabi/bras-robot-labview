# Bras robotisé à quatre servomoteurs piloté sous LabVIEW

Projet LabVIEW (module HAE705) du Master 1 EEA parcours Robotique, Université de Montpellier, 2026/2027, réalisé en binôme avec **Dayan Ammoury**.

Un bras à quatre servomoteurs (base, épaule 1, épaule 2 et pince) est commandé depuis une interface LabVIEW. La communication avec la carte Arduino Mega 2560 passe par le toolkit **LINX** (MakerHub). Le programme a deux modes : un mode manuel où on bouge chaque articulation avec un curseur, et un mode apprentissage où on enregistre des positions pour les rejouer ensuite.

<!-- Ajouter ici une capture de la face avant :
<p align="center"><img src="images/face_avant.png" width="650"></p>
-->

## Diagramme

![Diagramme du VI](images/diagramme_bloc.png)

## Fonctionnement du VI

**Initialisation**
- `LINX Open` ouvre la liaison série avec l'Arduino Mega.
- `Servo Open` en mode *N Channels* sur les broches 2, 3, 5 et 6.

**Mode manuel** (dans la boucle While)
- Quatre curseurs de 0 à 180°, un par articulation.
- Chaque angle est converti en largeur d'impulsion pour le servo :

```
t (µs) = 10,3 x angle + 544        ->  de 544 µs (0°) à environ 2400 µs (180°)
```

- La valeur est convertie en U16 puis envoyée avec `Servo Set Pulse Width`.

**Mode apprentissage**
- Le bouton *Enregistrement de position* ajoute la position actuelle des quatre articulations dans un tableau 2D, gardé d'un tour de boucle à l'autre avec un registre à décalage.
- Quand on active *Mode Automatique*, le bras rejoue les positions enregistrées une par une.
- Pour éviter les mouvements brusques, le passage d'une position à la suivante est découpé en 50 pas d'interpolation, avec 20 ms d'attente entre chaque pas :

```
angle(i) = angle_départ + i x (angle_final - angle_départ) / (N - 1)      avec N = 50
```

**Arrêt**
- Le bouton Stop sort de la boucle, puis `Servo Close`, `LINX Close` et la gestion d'erreur.

## Matériel et logiciels

- Arduino Mega 2560
- Bras robotisé à quatre servomoteurs
- LabVIEW avec le toolkit LINX (le firmware LINX est chargé sur la carte avec le *LINX Firmware Wizard*)

## Lancer le projet

1. Installer LabVIEW et le toolkit LINX (via VI Package Manager).
2. Charger le firmware LINX sur l'Arduino Mega avec le *LINX Firmware Wizard*.
3. Ouvrir [`labview/bras_robot.vi`](labview/bras_robot.vi), choisir le bon port COM et lancer.

---
Mohammed EL OUAHABI · [LinkedIn](https://www.linkedin.com/in/mohammed-el-ouahabi)
