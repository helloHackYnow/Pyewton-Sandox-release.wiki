### Définition
L'attribut taille d'un corps défini la taille de son sprite (en pixels).  
Elle permet de repérer plus facilement les corps lors de la simulation mais n'a aucune influence sur cette dernière.

### Remarques :  
* Afin que le sprite d'un corps ne disparaisse pas ou n'occupe la totalité de l'écran après avoir changé l'échelle, des limites sont fixées dans le programme pour les multiplicateurs de tailles (x0.5 - x2).  
Cependant, une taille de départ trop "extrême" peut tout de même causer de tels débordements. 