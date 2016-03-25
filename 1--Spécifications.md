# Mission de Roger

Roger est un robot qui doit se déplacer de façon autonome ou piloté à distance par opérateur.
Cependant, la première grande étape de construction serait de parvenir à le faire avancer avancer en ligne droite.

Il serait composé de (première idée à paufiner):
* 2 roues motrices 
* 1 à 2 roues folles pour la stabilité
* 2 moteurs chargés d'entrainer les roues motrices
* une raspberry Pi 2
* un arduino ou pas ? (à envisager pour contrôler les moteurs si RPI pas assez réactif)
* une à 2 batteries
Roger doit se déplacer de façon autonome afin de couvrir entièrement une surface donnée.
Un opérateur doit aussi pouvoir prendre la main à distance afin de le diriger.

# Découpe fonctionnelle

La photo suivante présente le premier draft de découpe fonctionnelle imaginée.

![Draft1DecoupeFontionnelle](https://github.com/patard/Roger/blob/master/RogerFoncDraft.png)


# Spécifications moteur

Hypothèses de travail:
* roue 5cm de rayon: r (un tour de roue = 2*PI*r = 2PI*0.05  =0.314 mètres parcourus)
* vitesse max voulue : 5km/h (A définir) ?
* précision : 1cm (A définir) ?

Données moteur : 
* RPM : Vrad
* couple : C (traduction de la puissance)
* Tension: la tension à ses bornes et la vitesse de sortie sont liées. Plus la tension sera élevée et plus la vitesse sera grande.  Le moteur n’arrivera pas à tourner pour une tension trop basse. C’est un peu comme si vous aviez une tension de seuil de démarrage. En dessous de cette tension, le moteur est à l’arrêt, et au dessus il tourne correctement avec une relation de type « 100 trs/min/volts » (autrement dit, le moteur tournera à 100 tours par minutes pour 1 volt, puis 200 tours par minutes pour 2 volts et etc etc… bien entendu le 100 est pris comme un exemple purement arbitraire, chaque moteur a sa caractéristique propre)
* consommation en Ampères: pour avoir plus de couple le moteur consomme plus de courant. Autrement dit, plus le moteur doit entrainer qqch de lourd plus il consomme et donc plus la batterie se décharge vite.
* facteur de réduction : Fr
* résolution du compteur : res

Ce qui donne : 
* compte par révolution : res * Fr.
 Et comme une révolution vaut 360 degrés, on obtient : précision du codeur en degré = 360/ (res*Fr). 

Ce qui donne : 
* précision en cm = 2PI*r/(res*Fr).



Application numérique pour **roue de 5cm** et moteur https://www.pololu.com/product/2822 

exemple de specif d'un moteur:

* Gear ratio:	19:1
* Free-run speed @ 6V:	256 rpm
* Free-run current @ 6V:	250 mA
* Stall current @ 6V:	2500 mA
* Stall torque @ 6V:	42 oz·in
* Free-run speed @ 12V:	500 rpm
* Free-run current @ 12V:	300 mA
* Stall current @ 12V:	5000 mA
* Stall torque @ 12V:	84 oz·in
* Lead length:	11 in

on voit que vitesse à 6v = vitesse à 12V/2.

Pour Fr = 19 et res=64 on trouve une précison de 0.026 cm (A vérifier si me suis pas trompé dans les calculs).

Avec moteur 500RPM (à 12 volts), on a 500*0.314=157 metres parcourus par minutes (soit 9.420 km/h).

Rappel: en diminuant la tension on peut diminuer la vitesse.

 