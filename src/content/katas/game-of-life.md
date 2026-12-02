---
title: "🎮 Game of Life Kata"
description: "Implémentez le Jeu de la vie de Conway, un automate cellulaire où chaque cellule vit ou meurt selon ses voisines."
---

## Explication

*Le Jeu de la vie, imaginé par John Conway, est un automate cellulaire : une grille de cellules, vivantes ou mortes, qui évolue de génération en génération selon des règles simples.*

L'objectif de ce kata est de calculer la génération suivante à partir d'une grille donnée.

## Règles du jeu

Chaque cellule a 8 voisines (horizontales, verticales et diagonales). À chaque génération :
- Une cellule vivante avec moins de 2 voisines vivantes meurt (sous-population)
- Une cellule vivante avec 2 ou 3 voisines vivantes reste vivante
- Une cellule vivante avec plus de 3 voisines vivantes meurt (surpopulation)
- Une cellule morte avec exactement 3 voisines vivantes devient vivante (reproduction)

## Exemple

Un « clignotant » (blinker) alterne entre deux états :

```
. . . . .      . . . . .
. . X . .      . . . . .
. . X . .  ->  . X X X .
. . X . .      . . . . .
. . . . .      . . . . .
```
