**Le Deplieur 3d** est un logiciel permettant de créer un gabarit 2d vectoriel (format svg) à partir d'un volume sous la forme d'un fichier 3d (format obj). Le gabarit 2d sert à découper des pièces dans un matériau plat, papier, carton, tissu ou autre, dans le but de reconstituer le volume initial, à l'aide de pliages et assemblages des différentes pièces entre elles. Dans sa déclinaison papier, c'est une pratique popularitée sous le nom "papercraft". 

Le Déplieur 3d est la réécriture du Déplieur (voir [ici](https://github.com/gilboonet/Deplieur-CPP/wiki/Fran%C3%A7ais)) auquel il ajoute une vue 3d, ce qui permet de pouvoir l'utiliser de façon autonome (sans devoir passer par Wings 3d pour "colorier" les différentes pièces).


# 1. Description de l'interface
L'interface du Déplieur 3d est composée de 5 zones,
![]("https://github.com/gilboonet/Deplieur3D-CPP/blob/7dafaf881401c61c9dd2d2d2a88ea8314f84587d/DEPLIEUR_DOC_INTERFACE_1.png")
## 1. Barre d'icônes
## 2. (Vue) Tableau des couleurs/pièces
## 3. Vue 3d
## 4. Vue 2d
## 5. Barre de statut
Ces zones ne sont pas déplaçables mais toutes (sauf la barre de statut) peuvent être masquées, et le tableau ainsi que les deux vues (2d et 3d) peuvent être redimensionnées, en déplaçant les lignes situées entre elles.

![](https://github.com/gilboonet/Deplieur3D-CPP/blob/7dafaf881401c61c9dd2d2d2a88ea8314f84587d/DEPLIEUR_DOC_INTERFACE_2.png)
***
## 1. Barre d'icônes
Tout à gauche, une zone formant une barre d'icônes permet d'effectuer les opérations suivantes :
- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/note_add.png" width="24" height="24" > "Nouveau projet"
  - Demande un fichier **.obj** qui sera chargé et affiché dans la vue 3d
  - Le tableau des couleurs/pièces et la vue 2d sont réinitialisés
  - La 1ère ligne du tableau des couleurs/pièces (en blanc et nommée "Défaut") comporte toutes les facettes du volume
  - Le dépliage peut alors commencer en ajoutant une à une les couleurs/pièces nécessaires, et editant facettes et pièces.

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/file_open.png" width="24" height="24" > "Ouvrir projet"
  - Demande un fichier .obj.dep qui sera chargé, et affiché dans les différentes vues.

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/file_save.png" width="24" height="24" > "Sauver projet"

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/file_export.png" width="24" height="24" > "Exporter en SVG"

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/close.png" width="24" height="24" > "Quitter"

En dessous des icônes se trouvent 3 boutons,
```
 C pour la vue tableau des couleurs/pièces
3d pour la vue 3d
2d pour la vue 2d
```
permettant de montrer ou cacher la vue correspondante

La barre d'icônes elle-même peut être masquée en faisant glisser vers la gauche la ligne qui se trouve à sa droite.


## 2. (Vue) Tableau des couleurs/pièces
- À la droite de la barre d'îcones se trouve une zone étroite dans laquelle il y a un tableau listant les différentes couleurs/pièces utilisées pour le projet courant.
- J'utilise le terme "couleurs/pièces" parce que dans le Déplieur 3d, il y a unicité entre couleur et pièces, c'est-à-dire que toutes les  facettes d'une même couleur appartiennent à une même pièce (à la différence du Déplieur).
- Une couleur s'entend ici uniquement de façon interne au Déplieur 3d, ce n'est qu'une façon de différencier les pièces visuellement et n'a aucune incidence sur le rendu du gabarit (cependant, chaque ligne comporte deux couleurs, et la deuxième qui est pour le moment inutilisée pourrait servir comme couleur pour le rendu si les utilisateurs le demandent).

- Une ligne est consituée ainsi :
  - son n°
  - sa couleur (ainsi que sa couleur de rendu non utilisée pour le moment)
  - le nombre de facettes qu'elle comporte
  - son libellé

- La zone ne peut pas être étendue au delà de la dernière colonne du tableau.
- Au dessus du tableau se trouve une barre comportant un bouton "+" qui permet d'ajouter une nouvelle couleur/pièces.
- Un dépliage consiste à ajouter autant de couleurs/pièces que nécessaire pour que la 1ère ligne ait 0 facettes.


## 3. Vue 3d
- Après le tableau des couleurs/pièces, se trouve une zone dans laquelle sera visualisé le volume en 3d.
- Au début d'un projet, toutes les facettes sont blanches.
- Une fois que des couleurs/pièces ont été ajoutées, les facettes prennent la couleur de la pièce où elles ont été affectées.

- La vue est centrée sur le volume, mais si on zoome de façon à ne pouvoir visualiser qu'une portion du volume, il est possible d'utiliser les ascenseurs verticaux et/ou horizontaux pour la déplacer.
- Pour zoomer la vue 3d il faut garder le **bouton droit** de la souris appuyé tout en utilisant la **roulette** vers le haut pour zoomer et vers le bas pour dézoomer.
- Il est possible de tourner la vue selon les 3 axes X, Y et Z, en appuyant sur les touches adjacentes aux touches X, Y et Z, soit (pour un clavier AZERTY) :
  - **W** \<axe X\> **C**
  - **T** \<axe Y\> **U**
  - **A** \<axe Z\> **E**
- Il est aussi possible de tourner la vue à l'aide de la souris en plaçant le curseur dans la vue 3d, gardant la molette appuyée tout en déplaçant la souris. Cependant, si le volume est étroit sur l'un des axes il peut devenir difficile d'obtenir ainsi tous les déplacements possibles et il faut alors aussi utiliser le clavier.

- lorsque le curseur est au-dessus d'une facette, celle-ci s'assombrit, si elle fait partie d'une pièce la vue 2d indiquera la facette correspondante en l'assombrissant aussi.

- cliquer sur une facette essaie d'effectuer une action selon deux paramètres, d'une part la couleur courante, c'est-à-dire la ligne sélectionnée dans le tableau des Couleurs/Pièces, et d'autre part le couleur de la facette :
  - Si la facette n'est pas coloriée et que la couleur courante est le défaut (blanc), il n'y a rien à faire.
  - Si la facette n'est pas coloriée et que la couleur courante n'est pas le défaut, le Déplieur 3d va essayer d'ajouter la facette à la pièce correspondante en essayant en priorité de la lier avec la dernière facette traversée par le curseur. Si cet ajout ne vient pas chevaucher l'une des autres facettes déjà dans la pièce, la facette est ajoutée.
  - Si la facette est coloriée et que la couleur courante est le défaut (blanc), le déplieur 3d va essayer d'enlever la facette de la pièce dont elle fait partie, ce qui n'est possible que si cela ne rend orpheline (c'est-à-dire sans lien avec sa pièce) aucune autre facette de la même pièce.
  - Si la facette est coloriée et de la même couleur que la couleur courante, on se retrouve dans le troisième cas, l'enlèvement à sa pièce.
  - Si la facette est coloriée et d'une autre couleur que la couleur courante qui n'est pas le défaut (blanc), le déplieur va tenter d'abord d'enlever la facette de sa pièce, et si cela a été possible il va ensuite tenter de l'ajouter à la pièce correspondant à la couleur courante.
  - Un message est affiché dans la barre de statut dans tous les cas.

  - Lors d'un zoom où seule une partie du volume est visible, il est possible qu'une facette qui n'est visible que partiellement soit matérialisée par plus d'un triangle, de cela peut résulter un décalage lors d'une opération, il est donc préférable de n'agir que sur des facettes entièrement visibles dans la vue, même si cela n'est pas obligatoire.

## 4. Vue 2d

## 5. Barre de statut


# 2. Utilisation