# Matériel

## Raspberry pi 2
* (https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)

## Moteur(s)
quelques liens collectés

* http://computers.tutsplus.com/tutorials/controlling-dc-motors-using-python-with-a-raspberry-pi--cms-20051
* http://razzpisampler.oreilly.com/
* https://www.youtube.com/watch?v=JJXzlCK4vnY
* https://learn.adafruit.com/adafruit-motor-selection-guide
* http://eskimon.fr/68-arduino-6-le-mouvement-grace-aux-moteurs (moteur en général: un must pour les newbies)

Il y a 3 types de moteurs:
* les moteurs à courant continu (avec ou sans charbon - brush en anglish). 
* les servo-moteurs: permettent un contrôle de la direction. A noter qu'il existe un asservissement de la direction.
* les moteurs pas-à-pas : permettent un contrôle précis de la vitesse/position.

L'usage standard sur une voiture télécommandée ou un robot est d'avoir 1 ou 2 moteur(s) courant continu pour assurer la mobilité des roues arrières. Un servo-moteur sur le train avant pour contrôler la direction. Il faudra peut-être faire des essais avec une configuration de ce genre pour voir si la précision de déplacement est suffisante.

Note: spécifier la précision voulue.

Une alternative est de prévoir un moteur par roue motrice (donc 2). Ce moteur serait équipé d'un compteur en quadrature  afin de renseigner très précisément le déplacement effectué par chacune des roues. On parle alors d'odométrie. Un inconvénient est que prix des moteurs augmente. 
Exemple de prix:
* http://www.lextronic.fr/P5448-moteur-reducteur-avec-encodeur.html
* https://www.pololu.com/product/2823
* http://www.generationrobots.com/fr/400947-moteur-cc-pololu-25d-52l-avec-reducteur-34-1-et-encodeur-pololu.html

A voir, ce genre de moteur low-cost qui pourrait permettre d'avancer vite et pas cher sur le fonctionnel et l'asservissement : 
* http://www.dfrobot.com/index.php?route=product/product&product_id=827


Théorie:
* http://blog.3sigma.fr/arduino/tutoriel-arduino-asservissement-en-vitesse-dun-moteur-a-courant-continu/
* http://www.pobot.org/Asservissement-d-un-moteur-a.html
* http://www.ferdinandpiette.com/blog/2012/04/asservissement-en-vitesse-dun-moteur-avec-arduino/
* http://www.generationrobots.com/blog/en/2014/01/encodeurs-robotique-mobile/
* http://poivron-robotique.fr/Premier-pas-avec-des-moteurs-et.html
 



## Alimentation 
Il faut probablement 2 alimentations
* pour la raspberry
* pour le moteur


## outils design hard
* http://fritzing.org/home/

# OS de développement
Windows (lol)

Le projet sera fait en cross-compilation: le développement sera fait sur une machine différente de la cible.
Une idée serait de définir une VM (ubuntu ou autres) embarquant déjà tout ou du moins beaucoup des outils nécessaires au projet. De cette façon tout contributeur potentiel pourra bénéficier presque immédiatement d'un environnement opérationnel . La seule installation serait Oracle VM VirtualBox (https://www.virtualbox.org/).

Liste non exhaustives:
* OS : Ubuntu ?
* Git (version) + gitk 
* SDK (à compléter - version etc)
* python (version ?)
* eclipse base CDT Mars + plugin pydev + Git + mylyn github (pyunit etc ...)
* outils de dev arduino
* outils design circuit hard (à voir lequel)

TO confirm si c'est utile: créer un/des scripts de configuration pour le projet (positionne les variables d'environnement nécessaire, autres à définir)

# Langages de programmation
* C/C++ pour les modules
* VHDL si on utilise des FPGA
* Python pour les modélisations rapides et les scripts

## DBUS
DBus est un logiciel de communication inter-processus permettant à des applications de communiquer entre elles.
La différence avec CORBA est qu'il ne permet pas de communiquer entre différents systèmes. Il marche pour les processus d'un même système. TO confirm: il ne peut-être déployés sur des machines distinctes. Ceci dit, pour notre usage c'est suffisant.
http://www.yoannsculo.fr/introduction-au-systeme-de-communication-inter-processus-d-bus/

#Gconf
Git (latest version)

# Outils
* IDE : eclipse CDT + PyDev + (plug in mylyn pour liaison avec gitHub)
* Hébergement: gitHub