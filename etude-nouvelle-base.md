
http://letsmakerobots.com/node/6734

http://www.rugcommunity.org/page/dfrobot-hcrmobile-robot

https://www.youtube.com/watch?v=LyBPsznn0Fc



* chassis + moteurs + encodeurs :  
http://www.robotshop.com/eu/fr/base-mobile-hcr-dfrobot.html : 510 euros  

* controleur moteur (pont en H) :  
http://www.robotshop.com/eu/fr/controleur-double-moteur-14a-pololu.html : 64 euros ('tain se font plez les gars ! )  

# batterie puissance  

http://www.ensta-bretagne.fr/lebars/robots_batteries.pdf

## estimer la consommation

Le lien suivant explique comment estimer l'autonomie d'une batterie:  
https://zestedesavoir.com/tutoriels/1305/batterie-pile-et-autonomie-1/

Consommation moteurs:
Chaque moteur : 12volts, 1.4A = 17W

Arduino : 
http://gadgetmakersblog.com/arduino-power-consumption/
5V, 50mA 

Rpi : 
5V, 2A

regulateur de tension: 5V
http://www.robotshop.com/eu/fr/abaisseur-tension-5v-25a-d24v25f5.html


Donc, à la louche, autonomie estimée avec une batterie 12V 7AH: plusieurs heures.

## Batterie LiPo
La première idée était de partir sur des batteries de type LiPo (Lithium Polymère). Le lien suivant donne une explication sue les batteries LiPo : http://blog.patrickmodelisme.com/post/qu-est-ce-qu-une-batterie-lipo.  
Pour faire simple, on retiendra que les batteries LiPo constituent la dernière avancée disponible au grand public. Elles sont mieux que les batteries NiMh. En contrepartie, les LiPo sont un peu plus complexe à utiliser (cf notion d'équilibrage et surveillance de la décharge). En modélisme ces batteries sont souvent coupler avec un variateur ou ESC qui surveille la décharge de la batterie. Le lien suivant explique le rôle d'un variateur : http://www.rc-decouverte.com/t23-decouvrir-les-variateurs-esc-etancher-et-optimiser-le-refroidissement-de-votre-variateur-d-origine-et-programmer-son-vario-ae-2-et-ae-5-pour-scx10-et-tout-scale-trial.

## Batterie acid (ou au plomb)
C'est le même type de batterie que celle d'une voiture.   
Avantages:  
* la facilité d'utilisation (surveillance décharge moins critique). 
* grande capacité
* prix faible
* celle qui est conseillée par le revendeur du chassis (12V 7AH)

Inconvénients :  
* lenteur de chargement (problématique pour le modélisme mais pas pour nous).    

http://www.conrad.fr/ce/fr/product/250202/Batterie-Plomb-AGM-sans-entretien-12-V-7-Ah-Conrad-energy?ref=list


TODO : connectique batterie


* chargeur batterie

* circuit surveillance batterie (évite la totale décharge)

# Autre matos

* batterie RPi + arduino
TODO

* regulateur de tension pour alimenter RPI

* Arduino mega
* Arduino UNO ou nano (Q 5)
* RPi3


* capteurs
* SR 04 (Q 5)
* imu (Q2)

Liaison distance : 
* bluetooth ? 
* Wifi (module wifi à acheter)
