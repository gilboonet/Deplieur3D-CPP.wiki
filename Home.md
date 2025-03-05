# Introduction
**Le Deplieur 3d** est un logiciel permettant de créer un gabarit 2d vectoriel (format svg) à partir d'un volume sous la forme d'un fichier 3d (format obj). Le gabarit 2d sert à découper des pièces dans un matériau plat, papier, carton, tissu ou autre, dans le but de reconstituer le volume initial, à l'aide de pliages et assemblages des différentes pièces entre elles. Dans sa déclinaison papier, c'est une pratique popularitée sous le nom "papercraft". 

Le Déplieur 3d est la réécriture du Déplieur (voir [ici](https://github.com/gilboonet/Deplieur-CPP/wiki/Fran%C3%A7ais)) auquel il ajoute une vue 3d, ce qui permet de pouvoir l'utiliser de façon autonome (sans devoir passer par Wings 3d pour "colorier" les différentes pièces).

C'est un projet personnel que je tiens à partager librement, c'est pourquoi son code source est libre, et il est mis à disposition du public aussi bien sous la forme d'une application html/javascript utilisable directement depuis un navigateur internet, que sous la forme de logiciel à installer (version Windows et Linux, je ne ferai pas de version Mac même si j'ai pu compiler et tester sur cette plateforme).

Précisions sur le fichier .obj à utiliser : 
- Le dépliage numérique utilise un fichier 3d qu'il décompose en facettes, et la plus importante source de provenance de ces fichiers sont les sites internet proposant des ressources pour l'impression 3d. Or, les techniques d'impression peuvent atteindre des résolutions extrêmement fines, ce qui fait que ces fichiers comportent souvent un très grand nombre de facettes. Paradoxalement, le dépliage numérique génère des gabarits destinés à être assemblés à la main, donc ils doivent comporter un nombre de facettes compatibles, soit environ des facettes d'arêtes de plusieurs centimètres et d'un nombre total inférieur à 2000, le plus souvent environ 500, voire jusqu'à 200. Les fichiers .obj doivent donc comporter au maximum 2000 facettes, si possible triangulaires (sinon, le logiciel triangularisera ce qui augmentera leur nombre). Pour réduire le nombre d'un fichier 3d, l'exporter en .obj triangulaire, il y a de nombreuses solutions. 
- Le dépliage numérique s'appuie sur un algorithme nécessitant que le volume soit tel qu'aucune arête de soit partagée par plus de deux facettes, ce qui créé une T-jonction qui rend impossible la mise à plat, le volume est alors impossible à obtenir dans le monde réel. Pour la réduction du nombre de facettes, la triangularisation, la suppression des problèmes de T-jonction et l'export au format obj, il existe de nombreuses solutions, pour ma part j'utilise MeshLab, mais Blender fait aussi la même chose. Je vous invite à vous former à l'un de ces logiciels ou tout autre pour pouvoir travailler vos volumes de façon à les rendre utilisables avec le Déplieur 3d.
- Les dimensions du volume sont un autre paradoxe du dépliage numérique en ceci qu'un fichier 3d notamment au format .obj ne possède pas de dimensions "physique", les données sont dans une unité abstraite. Pour ma part depuis que j'utilise le format .obj pour la fabrication numérique, j'ai décidé de considérer que les unités d'un fichier .obj est 1 unité = 1 mm. Lors de la création d'un projet, une fois le fichier .obj choisi, celui-ci est chargé, il est alors possible de visualiser ses dimensions en entrant 1 dans la zone de saisie "Echelle" située premier en haut de la vue 2d, et de faire (appuyer sur la touche) "Entrée". Les dimensions sont alors affichées en bas dans la barre de statut en mm. Vous aurez compris que pour chager l'échelle du volume il suffit de changer l'échelle 1 pour une autre valeur, 2 pour la multiplier par 2, 0.5 pour la diviser par 2. Si un gabarit a déjà été créé, il change de dimension, et il ne reste plus qu'à adapter les pièces.


# 1. Description de l'interface
L'interface du Déplieur 3d est composée de 5 zones,
![](https://github.com/gilboonet/Deplieur3D-CPP/blob/7dafaf881401c61c9dd2d2d2a88ea8314f84587d/DEPLIEUR_DOC_INTERFACE_1.png)
- 1 Barre d'icônes
- 2 (Vue) Tableau des couleurs/pièces
- 3 Vue 3d
- 4 Vue 2d
- 5 Barre de statut

- Ces zones ne sont pas déplaçables mais toutes (sauf la barre de statut) peuvent être masquées.
- Les vues (tableau, 2d et 3d) peuvent être redimensionnées, en déplaçant les lignes situées entre elles.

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
  - Si la couleur défaut (blanc) contient des facettes c'est que certaines facettes ont besoin d'être ajoutée aux pièces existantes ou à de nouvelles pièces.
  - Pour le moment les marges servant de repère pour la découpe "print then cut" des machines de découpe ne sont pas sauvegardées, il faut les remettre si besoin.

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/file_save.png" width="24" height="24" > "Sauver projet"
  - Sauvegarde les données du projet dans un fichier au format ".obj.dep". Ce format est une façon de solutionner le problème de la récupération du volume utilisé dans un dépliage, en ceci que c'est un format compatible avec le format .obj, il suffit de l'ouvrir comme fichier .obj, ou si besoin de le renommer .obj pour l'ouvrir dans un logiciel d'édition 3d.

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/file_export.png" width="24" height="24" > "Exporter en SVG"
  - Crée le gabarit vectoriel représentant le dépliage, au format .svg.
  - C'est un fichier svg simple, organisé de façon à pouvoir être facilement utilisé avec une machine de découpe.
  - Cependant, contrairement au gabarit généré par le Déplieur, il n'est pas directement utilisable par le Design Space Cricut qui n'accepte que les chemins, car il sauve les numéros sous la forme de textes et non pas de chemin. Mon idée est de privilégier le "print then cut" qui permet de produire des gabarits de bien meilleure qualité graphique et découpés plus rapidement que si le tracé et la découpe doivent être faits par la machine. Mais pour obtenir un gabarit utilisable en svg dans le design space il suffit d'ouvrir le fichier dans Inkscape, de sélectionner toutes les balises texte et de les convertir en vectoriel puis sauver. Si besoin je pourrais faire une version 100% chemin, le code existant déjà.
  - Pour sauver le fichier en images png pour le "print then cut" il y q quelques petites manipulations à faire que je conseille d'ailleurs de faire pour tous les gabarits :
    - Vérifier que tous les numéros sont correctement placés, si besoin déplacer ceux qui débordent d'une face ou d'une languette.
    - Vérifier que toutes les languettes sont bien placées, si besoin éditer celles qui se chevauchent.
    - Sélectionner tous les chemins de coupe (contour rouge) et les simplifier (MAJ + J). Si l'opération s'est bien passée les pièces ont maintenant un fond légèrement gris, prévu pour faciliter la détection du "print then cut".
    - Ajouter autant de pages que nécessaire, et sur chaque page, placer le design bien au milieu, verticalement et horizontalement.
    - Pour un "print then cut", faire un export png page en mode "par lots", résolution 144 ppp et importer dans le Design Space.
    - pour imprimer, le faire directement depuis Inkscape.
    - pour créer un fichier .pdf, faire sauver sous... et choisir le format .pdf.

- <img src="https://github.com/gilboonet/Deplieur3D-CPP/blob/a1ad999c4e9b77ae8596982d28ad707377cdcd28/resources/close.png" width="24" height="24" > "Quitter"

En dessous des icônes se trouvent 3 boutons,

-  C pour la vue tableau des couleurs/pièces
- 3d pour la vue 3d
- 2d pour la vue 2d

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

  - Il peut être intéressant d'agrandir la surface de la vue 3d pour être à l'aise lors de son utilisation, pour cela on peut agrandir ou même maximiser la fenêtre de l'application, agrandir la vue elle-même en déplaçant la ligne horizontale qui est à sa droite, et enfin réduire ou cacher les autres zones. De même quand la vue 3d n'est plus utile elle peut être tout autant réduite, voire cachée.

## 4. Vue 2d

## 5. Barre de statut


# 2. Utilisation