Avec un dongle Edimax 7811Un, pas de driver au delà d'un noyau 3.9. Mon noyau est en version 4.4.

Donc, installation du driver en manuel : https://edimax.freshdesk.com/support/solutions/articles/14000035492-how-to-resolve-ew-7811un-built-in-driver-issues-in-linux-kernel-v3-10-or-higher.

```
$ sudo apt-get install linux-headers-$(uname -r) build-essential dkms
$ sudo reboot
...
$ git clone https://github.com/pvaret/rtl8192cu-fixes.git
$ sudo dkms add ./rtl8192cu-fixes
$ sudo dkms install 8192cu/1.11
$ sudo depmod -a
$ sudo cp ./rtl8192cu-fixes/blacklist-native-rtl8192.conf /etc/modprobe.d/
$ sudo cp ./rtl8192cu-fixes/8192cu-disable-power-management.conf /etc/modprobe.d/
$ sudo reboot
...
$ sudo apt-get install raspberrypi-kernel-headers
$ sudo dkms add ./rtl8192cu-fixes
$ sudo dkms install 8192cu/1.11
```