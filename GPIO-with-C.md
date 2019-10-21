Sur une carte SD Raspbian, récupérer la librairie C WiringPi.

```
$ ssh pi@192.168.1.62
[pi@raspberry]$ git clone git://git.drogon.net/wiringPi
[pi@raspberry]$ cd wiringPi
[pi@raspberry]$ git pull origin
[pi@raspberry]./build
```

Code de blink.c.

```
#include "../wiringPi/wiringPi/wiringPi.h"

int main (void)
{
  wiringPiSetup() ;
  pinMode(0, OUTPUT) ;
  for (;;)
  {
    digitalWrite(0, HIGH);
    delay(500) ;
    digitalWrite(0, LOW);
    delay(500) ;
  }
  return 0 ;
}
```

Compile.

```
[pi@raspberry]$ gcc blink.c -pthread -lwiringPi -lcrypt -lm -lrt -o blink
```

Cablage (une led + 1 resistance 220ohm, voir le blink déjà utilisé avec l'Arduino starter kit).

Mappging des PIN du Rpi avec celles de wiringPi sur __http://wiringpi.com/pins/__.
