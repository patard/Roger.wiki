# Base HCR de chez DFROBOTS

Cette base est constituée d'un chassis, de 2 moteurs avec leurs encodeurs.

lien commercial vers chassis + moteurs + encodeurs (510 euros) : http://www.robotshop.com/eu/fr/base-mobile-hcr-dfrobot.html 

http://letsmakerobots.com/node/6734 : exemple de réalisation avec le chassis

http://www.rugcommunity.org/page/dfrobot-hcrmobile-robot : collection de videos montrant l'assemblage

https://www.youtube.com/watch?v=LyBPsznn0Fc : video montrant l'assemblage
  

# Batterie (autonomie énergétique)

http://www.ensta-bretagne.fr/lebars/robots_batteries.pdf : etude sur les batteries utilisées dans des projets de robotique

## Estimation la consommation

Le lien suivant explique comment estimer l'autonomie d'une batterie: https://zestedesavoir.com/tutoriels/1305/batterie-pile-et-autonomie-1/

Consommation:
* Chaque moteur : 12volts, 1.4A = 17W
* Arduino : http://gadgetmakersblog.com/arduino-power-consumption/   soit 5V, 50mA 
* Rpi :  5V, 2A

Donc, à la louche, l'autonomie estimée avec une batterie 12V 7AH: 2 à 3 heures minimum s'il roule tout le temps.

## Batterie LiPo
La première idée était de partir sur des batteries de type LiPo (Lithium Polymère). Le lien suivant donne une explication sue les batteries LiPo : http://blog.patrickmodelisme.com/post/qu-est-ce-qu-une-batterie-lipo.  
Pour faire simple, on retiendra que les batteries LiPo constituent la dernière avancée disponible au grand public. Elles sont mieux que les batteries NiMh. En contrepartie, les LiPo sont un peu plus complexe à utiliser (cf notion d'équilibrage et surveillance de la décharge). En modélisme ces batteries sont souvent couplées avec un variateur ou ESC qui surveille la décharge de la batterie. Le lien suivant explique le rôle d'un variateur : http://www.rc-decouverte.com/t23-decouvrir-les-variateurs-esc-etancher-et-optimiser-le-refroidissement-de-votre-variateur-d-origine-et-programmer-son-vario-ae-2-et-ae-5-pour-scx10-et-tout-scale-trial.

## Batterie acid (ou au plomb)
C'est le même type de batterie que celle d'une voiture.   
Avantages:  
* la facilité d'utilisation (surveillance décharge moins critique). 
* grande capacité
* prix faible
* celle qui est conseillée par le revendeur du chassis (12V 7AH)

Inconvénients :  
* lenteur de chargement (problématique pour le modélisme mais pas pour nous).
* poids    

http://www.conrad.fr/ce/fr/product/250202/Batterie-Plomb-AGM-sans-entretien-12-V-7-Ah-Conrad-energy?ref=list


TODO : connectique batterie


* chargeur batterie

http://chargeur-batteries-plomb-12v-24v.over-blog.com/

http://www.conrad.fr/ce/fr/product/250338/Chargeur-automatique-daccus-au-plomb-H-Tronic-AL-300-Pro?ref=list

* circuit surveillance batterie (évite la totale décharge)

https://skyduino.wordpress.com/2012/08/09/arduino-mesurer-la-tension-dun-batterie/  
https://openclassrooms.com/forum/sujet/arduino-mesurer-la-charge-d-une-batterie

Avec uniquement la tension,on ne peut pas avoir quelque chose de précis.  
En effet, voici la courbe de décharge d'une batterie plomb de 1 éléments (pour une batterie 12V, il faut multiplier par 6) :

Lorsque tu mesures 2.3*6 = 13.8V, la batterie est chargée à 100%, il lui reste donc 100% de sa capacité soit 6Ah  
Lorsque tu mesures 2.1*6 = 12.6V, la batterie est chargée à 80%, il lui reste donc 6Ah*80% = 4.8Ah  
Lorsque tu mesures 2.0*6 = 12.0V, la batterie est chargée à 20%, il lui reste donc 6Ah*20% = 1.2Ah  

Bref, une chute d'à peine 0.6V correspond à 60% de l'autonomie de la batterie donc c'est impossible d'avoir quelque chose de précis et fiable. De plus, la tension dépend aussi de la température et de la consommation donc ça rend la chose encore plus dure. Pour être précis, il faut impérativement mesurer et intégrer le courant que la batterie débite.

* batterie RPi + arduino
http://www.magdiblog.fr/divers/comment-alimenter-votre-raspberry-pi-avec-une-batterie/  
https://openclassrooms.com/forum/sujet/alimentation-raspberry-1 ou l'on apprend qu'alimenter RPi avec broche GPIO n'est pas si malin que ca. Mais aussi qu'il nous faut un regulateur de tension à découpage pour Arduino et RPi.

Le Nano peut être alimenté par le PC via le connecteur USB mini-B, de 7 à 12V via la pin 30 (Vin) ou via une alimentation 5V régulée sur la pin 27 (5v). Le Nano sélectionne automatiquement son alimentation sur la source au voltage le plus élevé.


# Recapitulatif

* base + moteurs + encodeurs : http://www.robotshop.com/eu/fr/base-mobile-hcr-dfrobot.html : 510 euros

* batterie + chargeur + fils : 20 + 15 + 10 soit environ 50 euros

* controleur moteur (pont en H) :  
http://www.robotshop.com/eu/fr/controleur-double-moteur-14a-pololu.html : 64 euros ('tain se font plez les gars ! )
http://www.robotshop.com/eu/fr/controleur-deux-moteurs-dc-10a-5-30v.html : 15 euros

* regulateur de tension pour alimenter RPI (*2): http://www.robotshop.com/en/125v-35v-3a-adjustable-step-down-voltage-regulator.html : 10 euros

* Arduino mega : http://www.robotshop.com/en/arduino-mega-2560-microcontroller-rev3.html : 36 euros

* Arduino UNO ou nano (Q 5)
* RPi3 : environ 50 euros
* boitier Rpi3 : 5 euros


* capteurs
  1. SR 04 (* 5) : http://www.robotshop.com/en/hc-sr04-ultra01-ultrasonic-range-finder.html  3.5 dollars chacun
  1. imu  : http://www.robotshop.com/en/9dof-motiontracking-mems-imu.html 30euros

* fils électriques (gros moteurs/batteries, fin circuit commande, fin avec embout)
* breadboard 800 trous


Liaison distance : 
* bluetooth ? 
* Wifi (module wifi à acheter)
