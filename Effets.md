L'onglet "effets" du panneau des paramètres permet de modifier les paramètres liés aux différents effets graphiques de la simulation.

## Paramètres : 

* **Orbites :**
>Pyewton Sandbox offre la possibilté d'afficher la trajectoire des corps. Pour se faire, les positions successives de chaque corps sont conservées en mémoires et affichées sous la forme de points de la même couleur que le corps.  
>Ce paramètre permet d'activer ou de désactiver ce système de visualisation de trajectoires.

* **Particules d'orbite :**
>L'implémentation du système de visualisation de trajectoires est flexible, mais peut rapidement se révéler gourmant en mémoire et en performance (malgrès le système de batchs d'OpenGL).  
>Il se révèle alors utile de pourvoir limiter le nombre de ces points affichés en même temps. Une fois le nombre maximal atteint, le programme supprime de la mémoire les points les plus anciens avant d'ajouter de nouveaux points.  
>Ce paramètre permet de régler le nombre maximal de point conservé en mémoire.

* **Arrière-plan :**
>L'arrière-plan est géré par un shader spécialement conçu pour Pyewton Sandbox, qui permet l'affichage des axes vertical et horizontal et d'un arrière-plan étoilé qui apporte de l'ésthetisme au programme.  
>En fonction du nombre d'étoiles affichées, ce shader peut-être gourmant en ressource et peut mener à un affichage saccadé, en particulier sur des machines ne disposant pas d'un GPU dédié.  
>Ce paramètre permet de choisir entre plusieurs préréglages :  
> * Epuré : n'affiche que les axes.
> * Beau : affiche les axes + 100 étoiles réparties sur 5 couches.
> * Magnifique : affiche les axes + 300 étoiles reparties sur 15 couches.
> * Pyewton Gigachad : affiche les axes + 600 étoiles reparties sur 30 couches