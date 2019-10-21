Links :
+ https://business.tutsplus.com/tutorials/controlling-dc-motors-using-python-with-a-raspberry-pi--cms-20051

Pour connaître le numérotage des PIN de la GPIO, trouver avant tout le revision code du Raspberry.
```
pi@raspberrypi:~ $ cat /proc/cpuinfo
processor	: 0
model name	: ARMv6-compatible processor rev 7 (v6l)
BogoMIPS	: 697.95
Features	: half thumb fastmult vfp edsp java tls
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xb76
CPU revision	: 7

Hardware	: BCM2835
Revision	: 000e
Serial		: 00000000fe901baf
```

Le revision code est 000e, soit un Rpi B rev2 suivant le tableau ici : https://www.raspberrypi.org/documentation/hardware/raspberrypi/revision-codes/README.md

Avec un L293D.

| L293 | RPI Blobber, moteur ou battery |
|---|---|
| 1 (enable 1,2) | #25 |
| 2 (in 1) | #24 |
| 3 (out 1) | moteur arrière fil rouge |
| 4 (gnd) | GND |
| 5 (gnd) | GND |
| 6 (out 2) | moteur arrière fil noir |
| 7 (in 2) | #23 |
| 8 (vcc 2) | batterie fil rouge |
| 9 (vcc 1) | 5v0 |
| 10 (in 4) | MOSI |
| 11 (out 4) | moteur avant fil noir |
| 12 (gnd) | GND |
| 13 (gnd) | GND |
| 14 (out 3) | moteur avant fil rouge |
| 15 (in 3) | MISO |
| 16 (enable 3,4) | SCLK |

Le Pi clobber doit être connecté avec le fil de couleur vers le haut du bornier GPIO (3V3 et 5V power).

Test.

```
$ curl -v --request GET --location http:/192.168.1.45:5000/get_image --output image.jpg
$ curl -v --request POST --location http:/192.168.1.45:5000/forward
$ curl -v --request POST --location http:/192.168.1.62:5000/back
$ curl -v --request POST --location http:/192.168.1.62:5000/left
```
