### Définition
L'attribut position de départ d'un corps défini la distance sur les axes x et y du corps à l'origine du repère (exprimée en mètres).
Il possède donc deux composantes : une distance x et une distance y.

Les distance peuvent être indiquées en utilisant une notation scientifique: 
> Ex : 150 000 000 000 -> 150E+9

### Remarques :  
* Dû aux limites de précisions sur les très grands nombres en python, les distances trop importantes peuvent se retrouver légèrement modifiées : 
   > La distance terre/soleil : 
   >> Valeur entrée : x = 0, y = 150E+9
   >> Valeur retenue par le programme : x = 0, y = 149597870000.00006
 
   Ces imprécisions sont cependant suffisamment légères pour ne pas influer sur le résultat.