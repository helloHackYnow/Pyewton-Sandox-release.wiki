## Architecture du logiciel

Pyewton Sandbox est organisé en deux programmes distincts : 
* Un 'launcher', qui permet de modifier de manière intuitive les paramètres de la simulation et de lancer cette dernière.
* Le programme de simulation en lui même. Ce dernier pourra à l'avenir être utilisé seul en utilisant son api (pas encore documenté).

## Lancement du programme

Pour lancer le programme, simplement lancer ````main.py```` dans le répertoire principal du projet.
Pour ce faire : 
* Naviguer jusqu'au répertoire du projet
   ````
   cd C:\repertoire\du\projet\Pyewton_Sandbox
   ````
* Executer la commande suivante : 
````
py main.py
````
Sur Windows, le programme demande automatiquement les privilèges administrateurs au lancement. Si vous ne souhaitez pas ou que vous ne pouvez pas lancer le programme en mode administrateur, vous pouvez spécifier l'argument "non-administrateur" de la façon suivante :  
````
py main.py --na
````