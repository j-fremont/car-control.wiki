Install.

```
[pi@raspberry]$ pip install RPi.GPIO
```

Code de blink.py

```
import RPi.GPIO as GPIO
import time

pin=17

GPIO.setmode(GPIO.BCM)
GPIO.setup(pin, GPIO.OUT, initial = GPIO.HIGH)

while True:
        GPIO.output(pin, not GPIO.input(pin))
        time.sleep(0.5)
```

Le Pi clobber doit être connecté avec le fil de couleur vers le haut du bornier GPIO (3V3 et 5V power).

Dans gpio_bcm_board_rev1.png et gpio_bcm_board_rev2.png, les chiffres dans les carrés verts sont les BCM, les chiffres dans les ronds sont les BOARD.
