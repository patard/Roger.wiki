# Mission de Roger

Roger doit se déplacer de façon autonome afin de couvrir entièrement une surface donnée.
Un opérateur doit aussi pouvoir prendre la main à distance afin de le diriger.

# Découpe fonctionnelle

La photo suivante présente le premier draft de découpe fonctionnelle imaginée.

![Draft1DecoupeFontionnelle](https://github.com/patard/Roger/blob/master/RogerFoncDraft.png)


# Spécifications moteur

Hypothèses de travail:
* roue 5cm de rayon: r
* vitesse max voulue 5km/h
* précision : 1cm

Données moteur : 
* RPM : V
* couple : C (traduction de la puissance)
* Tension
* consommation en Ampères
* facteur de réduction : Fr
* résolution du compteur : res

Ce qui donne : 
* compte par révolution : res * Fr. Et comme une révolution vaut 360 degrés, on a : précision du codeur en degre = 360/ (res*Fr). En cm cela donne : 2pi*r/(res*Fr).


https://www.pololu.com/product/2822 
Application numérique pour roue de 5cm et moteur Fr = 19, res=64. Précison de 0.026 cm (A vérifier si me suis pas trompé dans les calculs)