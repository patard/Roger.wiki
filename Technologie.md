# Matériel

## Raspberry pi 2
* (https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)

## Moteur : ADU
quelques liens collectés

* http://computers.tutsplus.com/tutorials/controlling-dc-motors-using-python-with-a-raspberry-pi--cms-20051
* http://razzpisampler.oreilly.com/
* https://www.youtube.com/watch?v=JJXzlCK4vnY
* https://learn.adafruit.com/adafruit-motor-selection-guide
* http://eskimon.fr/287-arduino-602-un-moteur-qui-de-la-tete-le-servo-moteur (tres bonne explication servo-moteur)
* http://eskimon.fr/68-arduino-6-le-mouvement-grace-aux-moteurs (moteur en général: un must pour les newbies)

## Alimentation 
Il faut probablement 2 alimentations
* pour la raspberry
* pour le moteur


## outils design hard
* http://fritzing.org/home/

# OS de développement
Windows (lol)

Le projet sera fait en cross-compilation: le développement sera fait sur une machine différente de la cible.
Une idée serait de définir une VM (ubuntu ou autres) embarquant déjà tout ou du moins beaucoup des outils nécessaires au projet. Pour ce faire chacun pourra installer Oracle VM VirtualBox (https://www.virtualbox.org/)
Liste non exhaustives:
* OS : Ubuntu ?
* Git (version) + gitk 
* SDK (à compléter - version etc)
* python (version ?)
* eclipse base CDT Mars + plugin pydev + Git + mylyn github (pyunit etc ...)

TO confirm si c'est utile: créer un/des scripts de configuration pour le projet (positionne les variables d'environnement nécessaire, autres à définir)

# Langages de programmation
* C/C++ pour les modules
* VHDL si on utilise des FPGA
* Python pour les modélisations rapides et les scripts

## DBUS
http://www.yoannsculo.fr/introduction-au-systeme-de-communication-inter-processus-d-bus/

#Gconf
Git (latest version)

# Outils
* IDE : eclipse CDT + PyDev + (plug in mylyn pour liaison avec gitHub)
* Hébergement: gitHub