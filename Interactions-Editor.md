Vous trouverez ci-dessous les différentes façon d'interagir avec l'éditeur de paramètres.  

Au lancement, le programme devrait présenter un interface semblable à celle-ci :  

![Interface de départ](https://github.com/helloHackYnow/Pyewton-Sandox-release/blob/main/Assets/Documentation/basic_interface.png)  

Après avoir chargé une configuration, l'interface devrait être semblable à celle-ci : 

![Interface avec config](https://github.com/helloHackYnow/Pyewton-Sandox-release/blob/main/Assets/Documentation/loaded_interface.png) 

## La barre des menus :  
Nous appelons "barre des menus" la partie suivante de l'interface :  

![Barre des menus](https://github.com/helloHackYnow/Pyewton-Sandox-release/blob/main/Assets/Documentation/menu_bar.png)
* La section "Fichier" permet les actions suivantes:  
  * ``Nouvelle configuration`` : Créé un fichier de configuration vide.
  * ``Ouvrir configuration`` : Permet d'ouvrir un fichier de configuration au format ``.json``.
  * ``Enregistrer`` : Sauvegarde les modifications apportées à la configuration dans son fichier d'origine.
  * ``Enregistrer sous`` : Sauvegarde les modifications apportées à la configuration dans un nouveau fichier.  

* La section "Application" permet les actions suivantes : 
  * ``Thème de l'application`` : Permet de changer l'aspect de l'interface.
  * ``Recharger l'application`` : Redémarre entièrement l'application en sauvegardant son état actuel dans un fichier temporaire.  

## Le menu de gauche : 
Nous appelons "menu de gauche" la partie suivante de l'interface :  

![Menu de gauche](https://github.com/helloHackYnow/Pyewton-Sandox-release/blob/main/Assets/Documentation/left_menu.png) 

* Les boutons du menu déroulant permettent d'éditer les propriétés des corps associés aux boutons.
* Le bouton ``Ajouter un corps`` permet de créer un corps et d'éditer ses propriétés.
* Le bouton ![paramètres](https://github.com/helloHackYnow/Pyewton-Sandox-release/blob/main/Assets/Documentation/settings.png) permet d'ouvrir l'éditeur des paramètres de la simulation.
* Le bouton ``start`` permet de lancer la simulation avec les paramètres actuels.

## Le cadre de prévisualisation : 
Nous appelons "cadre de prévisualisation" la partie suivante de l'interface : 
 ![Cadre de prévisualisation](https://github.com/helloHackYnow/Pyewton-Sandox-release/blob/main/Assets/Documentation/preview_canvas.png)   
L'utilisateur peut interagir avec le cadre de prévisualisation des manières suivantes :    
* Glisser déposer un corps pour modifier sa position de départ.
* Glisser déposer la flèche d'un corps pour modifier sa vitesse de départ.
* Double-clique sur un corps pour éditer ses paramètres.

