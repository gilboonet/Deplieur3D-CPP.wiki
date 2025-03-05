**Le Deplieur 3d** est un logiciel permettant de créer un gabarit 2d vectoriel (format svg) à partir d'un volume sous la forme d'un fichier 3d (format obj). Le gabarit 2d sert à découper des pièces dans un matériau plat, papier, carton, tissu ou autre, dans le but de reconstituer le volume initial, à l'aide de pliages et assemblages des différentes pièces entre elles. Dans sa déclinaison papier, c'est une pratique popularitée sous le nom "papercraft". 

Le Déplieur 3d est la réécriture du Déplieur (voir [ici](https://github.com/gilboonet/Deplieur-CPP/wiki/Fran%C3%A7ais)) auquel il ajoute une vue 3d, ce qui permet de pouvoir l'utiliser de façon autonome (sans devoir passer par Wings 3d pour "colorier" les différentes pièces).


# 1. Description de l'interface
L'interface du Déplieur 3d est composée de 5 zones,
<img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/DEPLIEUR_DOC_INTERFACE_1.png" width="24">
## 1. Barre d'icônes
## 2. Tableau des couleurs/pièces
## 3. Vue 3d
## 4. Vue 2d
## 5. Barre de statut
![](https://github.com/gilboonet/Deplieur3D-CPP/blob/7dafaf881401c61c9dd2d2d2a88ea8314f84587d/DEPLIEUR_DOC_INTERFACE_2.png)
***
## 1. Barre d'icônes
Tout à gauche, une barre comportant des icônes permet d'effectuer les opérations suivantes :
- ![](https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/note_add.png) "Nouveau projet".
Demande un fichier .obj qui sera chargé et affiché dans la vue 3d
Le tableau des couleurs/pièces et la vue 2d sont réinitialisés
La 1ère ligne du tableau des couleurs/pièces (facette non utilisées, en blanc) comporte alors toutes les facettes du volume

## 2. Tableau des couleurs/pièces
À la droite de la barre d'îcones se trouve une zone étroite dans laquelle il y a un tableau listant les différentes couleurs/pièces utilisées pour le projet courant.
J'utilise le terme "couleurs/pièces" parce que dans le Déplieur 3d, il y a unicité entre couleur et pièces, c'est-à-dire que toutes les facettes d'une même couleur appartiennent à une même pièce (à la différence du Déplieur).
Une couleur s'entend ici uniquement de façon interne au Déplieur 3d, ce n'est qu'une façon de différencier les pièces et n'a aucune incidence sur le rendu du gabarit (cependant, chaque ligne comporte deux couleurs, et la deuxième qui est pour le moment inutilisée pourrait servir comme couleur pour le rendu si les utilisateurs le demandent).

## 3. Vue 3d

## 4. Vue 2d

## 5. Barre de statut


# 2. Utilisation