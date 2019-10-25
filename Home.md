L'objectif est de récupérer une voiture télécommandée et de la piloter à distance via une app web.

![pictures/schema.png](https://github.com/j-fremont/car-control/blob/master/pictures/schema.png)

Matériel : une voiture télécommandée HS (moteurs bons mais chip TX-RX douteux), un Raspberry, une webcam, un dongle wifi.

Sur la voiture : Rpi, camera, motorshield (moteur), servo-moteur (direction).

La caméra capture une image par seconde.

Un serveur Flask sur le Rpi :
- un service GET pour récupèrer la dernière image capturée par la webcam.
- des services POST pour commander les moteurs.

Sur le PC, une app React :
- qui récupère et affiche l'image récuperée via le service.
- qui donne des contrôles pour appeler les services de commande des moteurs.

Récuperation d'une télécommande de PS4 : connexion de la TC sur un port USB, elle est vue sur /dev/hidraw1.

