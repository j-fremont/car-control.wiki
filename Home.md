L'objectif est de récupérer une voiture télécommandée et de la piloter à distance via une app web.

Matériel : une voiture télécommandée HS (moteurs bons mais chip TX-RX douteux), un Raspberry, une webcam, un dongle wifi.

Sur la voiture : Rpi, camera, motorshield (moteur), servo-moteur (direction).

La caméra capture une image par seconde.

Un serveur Flask sur le Rpi :
- un service GET pour récupèrer la dernière image capturée par la webcam.
- des services POST pour commander les moteurs.

Sur le PC, une app React :
- qui récupère et affiche l'image récuperée via le service.
- qui donne des contrôles pour appeler les services de commande des moteurs.

Le plus, récupérer la télécommande PS4 au lieu des contrôles de l'app React.

## Préparation et échauffement

Exploration de la GPIO du Raspberry, avec le blink d'une led.

### Flash d'une carte SD avec une image Raspbian


### Quelques tests du GPIO du Rpi en C


### Quelques tests du GPIO du Rpi en Python

Raison : choix d'un serveur Flask, donc passage du C au Python.


### Installation des utilitaires pour la webcam

On installe maintenant quelques utilitaires pour la webcam sur le Raspberry.


### Connexion du Raspberry en wifi


### Contrôle des moteurs de la voiture à partir du Raspberry

### Récuperation d'une télécommande de PS4

Connexion de la TC sur un port USB, elle est vue sur /dev/hidraw1.

