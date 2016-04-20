pour le 29/04:
- confirmer sélection moteur, roue, encodeur et pont en H

 regarder L298

- mettre à jour le wiki

voir si https://stackedit.io/editor peut être utile

- regarder les loggers possibles

Il faudrait qu'il soit thread safe. pantheios ? log4cxx ?

En python:
https://docs.python.org/2/library/logging.html#thread-safety

En c++:
https://cpplogging.codeplex.com/

y a aussi ce truc : http://logio.org/

- regarder comment gérer la configuration du logiciel 

Parametres possibles :
taille des roues, 
espacement des roues, 
poids?, 
puissance moteur, 
accélération maximale souhaitée, 
tension moyenne max cible pour une instruction max commandée, 
tension alimentation moteur, 

fichier xml, parsing ?

***
- DBUS

cf http://yoannsculo.developpez.com/tutoriels/linux/introduction-dbus/

