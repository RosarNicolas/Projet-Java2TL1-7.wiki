**<h1>Projet Java : Zombicide</h1>**

2TL1 :
Jordan Vankeerberghen, 
Loïc Persyn, 
Nicolas Rosar

Notre application se base sur un jeu de plateau. Pouvant accepté plusieurs joueurs. Les joueurs jouent à tour de rôle (après que les joueurs aient passé leur tour,  le tour passe aux zombies (non joueurs)). Le jeu se déroule sur un plateau sur lequel les personnages se déplacent jusqu’à atteindre un objectif pour terminer le jeu. Les joueurs doivent atteindre ce but en survivant aux zombies se déplaçant.
Pour atteindre ce but, les joueurs disposent de 3 actions (un point sur 3 par action) :
(les points d’action peuvent augmenter selon les niveaux des personnages)
-	Fouiller;
-	Se déplacer;
-	Attaquer.

Pour cette dernière action, les personnage peuvent se battre avec des armes possédant différents dégâts d’attaque (peut-être coup critique aussi) et avoir des chances de toucher ou de rater l’ennemi (échec critique). Chaque personnage peut avoir jusqu’à 2 armes (pas de durabilité) qu’il aura trouvées en fouillant ou avec l’arme par défaut qu’il obtient au début du jeu. Plusieurs armes seront disponibles ( shotgun, pistolet, ak-47, carabine, poignard, hache, pied de biche, arc à flèche, MAC-10 …) chacune avec leurs caractéristiques propres.

L’action <i>fouiller</i> permet donc de trouver des armes en fouillant certaines pièces. Selon un facteur chance, les personnages trouveront une arme ou non. Les personnages doivent trouver une carte magnétique en fouillant et se rendre à la sortie pour terminer le jeu. Tant que tous les joueurs ne sont pas mort (point de vie à 0), la partie continue.

L’action <i>attaquer</i> sert aux personnage pour se défendre contre les zombies si ils en rencontrent. Ils peuvent se défendre avec les armes trouvées. Chaque arme possède des caractéristiques différentes (dégâts, coups critiques, échec critique, portée).

Chaque personnages (peut-être différentes classes) est identifié par un numéro, caractérisé par sa vie, ses points d’action (pouvant augmenter), 2 emplacements d’armes et de chance (paramètre intervenant dans le système pour trouver des objets en « fouillant » (pas sûr de conserver chance).

<h2>Les Zombies...</h2>
En ce qui concerne les zombies, ils ont des points de vie, des points d'actions, un identifiant et un nom.
Leurs points de vie est un nombre défini qui correspond au nombre de vies qu'ils ont avant de mourrir
Leurs points d'action est également un nombre défini. Il peuvent soit infliger des dégâts ou se déplacer, en fonction du nombre de points d'action qu'ils ont.<br>
Ils possèdent également un identifiant qui correspond à leur type : <br>
<ul>
<li>Identifiant 1 : Walker</li>
<li>Identifiant 2 : Runner</li>
<li>Identifiant 3 : Fatty</li>
<li>Identifiant 4 : Crawler</li>
</ul>
<h3>Description des zombies</h3>
Un <b>WALKER</b> peut marcher. Il a 1 point de vie ainsi qu'1 point d'action.<br>
Un <b>RUNNER</b> peut courrir. Il a 1 point de vie et 2 points d'action.<br>
Un <b>FATTY</b> est une zombie de corpulence importante qui ne peut pas courir. Il marche très lentement et à 2 points de vie ainsi qu'1 seul point d'action.<br>
un <b>CRAWLER</b> rampe au sol. Il possède 1 point de vie ainsi qu'1 seul point d'action.<br>