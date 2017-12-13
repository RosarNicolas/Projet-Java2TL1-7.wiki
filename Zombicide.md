Notre application se base sur un jeu de plateau. Pouvant accepter plusieurs joueurs. Les joueurs jouent à tour de rôle (après que les joueurs aient passé leur tour,  le tour passe aux zombies (non joueurs)). Le jeu se déroule sur un plateau sur lequel les personnages se déplacent jusqu’à atteindre un objectif pour terminer le jeu. Les joueurs doivent atteindre ce but en survivant aux zombies se déplaçant.
Pour atteindre ce but, les joueurs disposent de 6 actions  :
-    Fouiller 🔍
-    Se déplacer 🐇  
-    Attaquer 🗡 
-    Attendre
-    Consulter vos informations
-    Jeter une arme ///a expliquer


L’action <i>fouiller</i> permet donc de trouver des armes en fouillant certaines pièces. Selon un facteur chance, les personnages trouveront une arme ou non. Tant que tous les joueurs ne sont pas morts (points de vie à 0), la partie continue. Cette action coûte un point d'action.

L’action <i>attaquer</i> sert aux personnages d'attaquer les zombies qu'ils rencontrent avec les armes préalablement trouvées grâce à la méthode "fouille". Chaque arme possède les caractéristiques différentes (identifiant, dégâts, portée, nombre de frappes, chance de toucher, coups critiques, échec critique ainsi que son nom). Cette action coûte un point d'action.

L'action <i>se déplacer</i> va permettre au joueur de déplacer son pion en disant à l'application dans quel sens il veut se déplacer. 4 directions sont autorisées : haut, bas, gauche et droite. Il se déplace dans une seule direction à la fois. Cette action coûte un point d'action.

L'action <i>attendre</i> permet au joueur d'attendre pendant un tour en perdant un point d'action. 

Si le personnage décide de <i>consulter ses informations</i> il peut voir sa position, l'emplacement de la sortie, le nombre de points de vie qu'il lui reste ainsi que les armes qu'il possède. Mais également, le nombre d'actions qu'il peut encore faire pendant ce tour. En consultant ses informations le jouer ne perd pas de point d'action.

L'action <i>jeter une arme</i> permet au joueur de se débarrasser d'une arme à la fois. Il lui suffit juste de préciser s'il veut jeter celle qui tient dans la main gauche ou dans la main droite. Cette action lui coûte 1 point d'action.

Chaque personnage est caractérisé pas un identifiant, ses points de vie, ses points d’action et sa position sur la carte. Il peut avoir jusqu'à 2 armes parmi une liste prédéfinie avec chacune leurs propres caractéristiques. 

<h2>Le Zombie...</h2>
En ce qui concerne le zombies, il a des points de vie, des points d'actions, un identifiant et un nom.
Ses points de vie est un nombre défini qui correspond au nombre de vies qu'il a avant de mourir
Ses points d'action est également un nombre défini. Il peut soit infliger des dégâts ou se déplacer, en fonction du nombre de points d'action qu'il a.<br>
Nous avons un zombie <i>walker</i> qui a 1 point de vie ainsi qu'un 1 point d'action.