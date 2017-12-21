## Installation du jeu
Vous devez créer un  projet contenant les répértoires habituels ainsi qu'un répertoire "res" qui contiendra toutes les images utilisées par l'interface graphique.
Le répertoire "src" contiendra un répertoire "main" qui sera le package de tous les fichiers de notre projet.
Ensuite il faut lancer en premier la méthode main() de la classe Serveur puis lancer la méthode main() de la classe JeuMVC
## Console
Pour pouvoir jouer en console, il suffit tout d’abord d'entrer votre pseudo. Ensuite, le jeu commence et devez dire ce que vous voulez faire parmi les 6 actions disponibles. Vous devrez parfois entrer des informations complémentaires comme par exemple lors de l'attaque vous devrez choisir une arme ainsi qu'un endroit à attaquer sous une forme bien précise (23 pour attaquer sur la case de coordonnées (2;3)).

## GUI
Vous disposez de 4 boutons pour effectuer les actions principales : 
- Fouiller (bouton 1)
- Attaquer (bouton 2)
- Déplacer (bouton 3)
- Attendre (bouton 4)

Si vous souhaitez attaquer un zombie, vous devez sélectionner une arme après avoir cliquer sur le bouton attaquer. Vous devez ensuite introduire les coordonnées de l'endroit où vous souhaitez attaquer. Les positions fonctionnent selon l'axe des abscisses et des ordonnées. Faites bien attention de séparer vos chiffres par un espace! 

En-dessous de ces boutons principaux, se trouvent les quatres boutons de directions pour les déplacements.

Dans la fenêtre inférieure, Vous recevrez des informations sur le déroulement de la partie ( objets trouvés, zombies tué, arme jetée ...).
La fenêtre inférieure à celle-ci est une fenêtre de chat communiquant avec un serveur qui vous renvoie des informations en fonctions des messages envoyés.

La fenêtre de droite représente la carte sur laquelle votre personnage se déplace. Celle-ci évoluera en fonction des déplacements de votre personnage et des zombies.
Les cases représentant des trous sont des zones non praticable par le personnage ainsi que les zombies.

La dernière fenêtre fournit plusieurs informations : 
- Vos points de vie 💔 
- Vos points d'action 🗡
- Vos armes 🔫

Il est possible que par malchance, vous trouviez un objet ne vous permettant pas d'infliger des dégâts aux zombies. Il vous est donc possible de jeter ces objets pour faire de la place dans votre inventaire. Pour cela, cliquer sur l'objet en question et ensuite, cliquer sur le bouton jeter.

Vous pouvez aussi attendre. Cette action consomme un point d'action.

## Descriptif des actions
6 actions sont à la disposition du survivant
-    Fouiller 🔍 (Entrez 1)
-    Attaquer 🗡 (Entrez 2)
-    Se déplacer 🐇  (Entrez 3)
-    Attendre 🤔 (Entrez 4)
-    Consulter vos informations ℹ️  (Entrez 5)
-    Jeter une arme 🔫 (Entrez 6)


L’action <i>fouiller</i> permet de trouver des armes en fouillant certaines pièces. Selon un facteur chance, le survivant trouvera une arme ou non. Tant que tous le joueur n'est pas mort (points de vie à 0), la partie continue. Cette action coûte un point d'action 🗡 .

L’action <i>attaquer</i> sert au survivant d'attaquer les zombies qu'il rencontre avec les armes préalablement trouvées grâce à la méthode "fouille". Chaque arme possède des caractéristiques différentes (identifiant, dégâts, portée, nombre de frappes, chance de toucher, coups critiques, échec critique ainsi que son nom). Cette action coûte un point d'action 🗡 .

L'action <i>se déplacer</i> va permettre au survivant de se déplacer sur la carte. Pour cela, le joueur doit dire à l'application dans quel sens il veut se déplacer. 4 directions sont autorisées : haut, bas, gauche et droite. Il se déplace dans une seule direction à la fois. Le joueur ne peut pas se deplacer sur une case trou, en dehors de la carte ou tant qu'il y a un zombie sur sa case. Cette action coûte un point d'action 🗡 .

L'action <i>attendre</i> permet au joueur d'attendre pendant un tour en perdant un point d'action 🗡 . 

Si le joueur décide de <i>consulter ses informations</i> il peut voir sa position, l'emplacement de la sortie, le nombre de points de vie qu'il lui reste ainsi que les armes qu'il possède. Mais également, le nombre d'actions qu'il peut encore faire pendant ce tour. En consultant ses informations le jouer ne perd pas de point d'action.

L'action <i>jeter une arme</i> permet au joueur de se débarrasser d'une seule arme à la fois. Il lui suffit juste de préciser s'il veut jeter celle qui tient dans la main gauche, en entrant "1" dans l'application, ou dans la main droite, en entrant "2" dans l'application. Cette action lui coûte 1 point d'action 🗡 .

Chaque personnage est caractérisé pas un identifiant, ses points de vie, ses points d’action et sa position sur la carte. Il peut avoir jusqu'à 2 armes parmi une liste prédéfinie avec chacune leurs propres caractéristiques. 

## Le zombie...
En ce qui concerne le zombie qui est de type <i>walker</i>, il a 1 point de vie, 1 point d'action, un identifiant et un nom.
Il peut soit infliger des dégâts ou se déplacer.<br>
Lorsque le zombie attaque un survivant il lui fait perdre 1 point de vie 💔 .