L'onglet "simulation" du panneau des paramètres permet de modifier les paramètres liés au fonctionnement de la simulation.

## Paramètres :

* **Multiplicateur temporelle** : 
>Nombre cible de secondes simulées chaque secondes réelles.  
>Par exemple, pour une valeur de 10, le programme essayera de simuler un écoulement de 10 secondes chaques secondes, ou de 10 minutes chaques minutes.  
>Cette valeur est un objectif qui n'est que rarement atteint en raison des limitations du système de planification des tâches de python.

* **Iterations par ut** : 
>Ce paramètre défini le nombre de fois par secondes simulées que le programme recalcul et met à jour les positions des corps et les forces qu'ils exercent les uns sur les autres.  
>Un nombre élévé s'accompagne d'un accroissement dans la précision de la simulation, mais également d'une perte de performance.
>Par exemple : dans le cas de l'étude de l'orbite de la terre autour du soleil, un nombre `itérations par ut ` élevé n'est pas désirable. Recalculer la position de la terre une fois par jour peut être considéré comme suffisant. On obtient alors :  
>>`itérations par ut ` = 1 / nb de secondes par jour, soit :  
>>`itérations par ut ` = 1 / 86 400 ≈ 1.2e-5  

* **Iterations max** : 
>Défini au bout de combien d'itérations de calcul la simulation s'arrête.  
>Peut être utile lors de tests de performance ou pour tester le caractère déterministe de notre programme.  
>Fixé à `-1`, la simulation ne s'arrête que lorsque l'utilisateur le souhaite.

* **Type de simulation** (experimental): 
>Permet de selectionner la règle utilisée pour le calcul des normes de vecteurs d'attractions.  
>Se référer à la [section dédiée]().