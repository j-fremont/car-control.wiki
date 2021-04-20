Avec un Raspberry Pi Zéro W.

### Première utilisation

Editer un fichier wpa_supplicant.conf dans la partition /boot.

```
country=FR
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="NETWORK-NAME"
    psk="NETWORK-PASSWORD"
}
```

Pour activer SSH, créer une fichier ssh.txt dans /boot.
