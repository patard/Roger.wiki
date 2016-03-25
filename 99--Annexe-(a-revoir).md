# Outils

## Matériels

* multimètre
* fer à souder
* tournevis
* dremel ??
* oscilloscope (voir si on peut en bricoler un ou en louer si nécessaire)

     http://www.semageek.com/diy-fabriquer-un-oscilloscope-usb-avec-un-kit-arduino/

     http://www.semageek.com/diy-transformer-votre-mobile-android-en-oscilloscope-numerique/

## Logiciels

* http://fritzing.org/home/ logiciel permettant dessiner des circuits électriques.


### OS de développement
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

###  Langages de programmation
* C/C++ pour les modules
* VHDL si on utilise des FPGA
* Python pour les modélisations rapides et les scripts

###  DBUS
DBus est un logiciel de communication inter-processus permettant à des applications de communiquer entre elles.
La différence avec CORBA est qu'il ne permet pas de communiquer entre différents systèmes. Il marche pour les processus d'un même système. TO confirm: il ne peut-être déployés sur des machines distinctes. Ceci dit, pour notre usage c'est suffisant.
http://www.yoannsculo.fr/introduction-au-systeme-de-communication-inter-processus-d-bus/

### Gconf
Git (latest version)




