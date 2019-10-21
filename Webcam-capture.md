Installation de fswebcam.

```
$ sudo apt-get install fswebcam
```

Capture d'une image.

```
$ fswebcam -r 640x480 --no-banner /tmp/image.jpg
```

Capture d'une image en boucle (toutes les 2 secondes).

```
$ fswebcam -r 640x480 --no-banner /tmp/image.jpg -l2
```

Parfois, la capture part en erreur avec :

```
VIDIOC_STREAMON...
Unable to use mmap
```
Débrancher/rebrancher la webcam corrige le problème (https://www.raspberrypi.org/forums/viewtopic.php?t=13360).
Peut-être une solution plus pérenne sur https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=35689&p=300710&hilit=bandwidth+quirk#p300710, non testée.

__Pour capturer une video (pas utilisé pour ce projet)__

Installation de ffmpeg.

```
$ sudo apt-get install ffmpeg
```

Capture d'une video.

```
$ ffmpeg -t 120 -f v4l2 -framerate 25 -video_size 640x80 -i /dev/video0 output.mkv
```

__Pour la video live (pas utilisé pour ce projet)__

Ou alors trouver le moyen de récupérer le flux vidéo côté PC... A voir.

Installation de mplayer.

```
$ sudo apt-get install mplayer
```

Capture d'une video.

```
$ mplayer tv:// -tv driver=v4l2
```
