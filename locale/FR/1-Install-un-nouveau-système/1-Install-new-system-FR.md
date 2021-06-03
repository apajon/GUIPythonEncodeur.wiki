- [1 - Installation d'un nouveau système](#1---installation-d-un-nouveau-syst-me)
  * [1.1 Écran tactile](#11--cran-tactile)
  * [1.2 Choisir le système d'exploitation](#12-choisir-le-syst-me-d-exploitation)
  * [1.3 Installer le système d'exploitation](#13-installer-le-syst-me-d-exploitation)
  * [1.4 RaspberryPi: Pour commencer](#14-raspberrypi--pour-commencer)
  * [1.5 Logiciel de l'encodeur (à faire)](#15-logiciel-de-l-encodeur----faire-)
    + [1.5.1 Avec un script](#151-avec-un-script)
    + [1.5.2 Avec le terminal de commandes](#152-avec-le-terminal-de-commandes)
    + [1.5.3 Fichiers Config](#153-fichiers-config)
  * [1.6 Régler l'orientation de l'écran tactile](#16-r-gler-l-orientation-de-l--cran-tactile)
    + [1.6.1 Avec un script](#161-avec-un-script)
    + [1.6.2 Avec le terminal de commandes](#162-avec-le-terminal-de-commandes)
  * [1.7 Installer VNC (optionner mais recommandé)](#17-installer-vnc--optionner-mais-recommand--)
    + [1.7.1 Sur le RaspberryPi](#171-sur-le-raspberrypi)
    + [1.7.2 À partir de l'ordinateur](#172---partir-de-l-ordinateur)
  * [1.8 Installer Mosquitto (optionnel mais recommandé)](#18-installer-mosquitto--optionnel-mais-recommand--)
    + [1.8.1 Avec un script](#181-avec-un-script)
    + [1.8.2 Avec le terminal de commandes](#182-avec-le-terminal-de-commandes)
  * [1.9 Installer le point d'accès (optionner mais recommandé)](#19-installer-le-point-d-acc-s--optionner-mais-recommand--)
    + [1.9.1 Avec un script](#191-avec-un-script)
    + [1.9.2 With command line](#192-with-command-line)
      - [1.9.2.1 Installer le logiciel](#1921-installer-le-logiciel)
      - [1.9.2.2](#1922)
      - [1.9.2.3 Configurer le dnsmask avec:](#1923-configurer-le-dnsmask-avec-)
      - [1.9.2.4 Configurer hostapd](#1924-configurer-hostapd)
    + [1.9.3 Raccourci sur le bureau](#193-raccourci-sur-le-bureau)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# 1 - Installation d'un nouveau système
## 1.1 Écran tactile
Connectez le RaspberryPi à l'écran tactile certifié.

![1](https://github.com/apajon/GUIPythonEncodeur/blob/f738b070a56b26b4eb2fb8a3b9175f67f15b2ff4/_IMAGES%20DOCUMENTATION/1.JPG)

_Figure 1. : Un RaspberryPi 4 (en haut) connecté à l'écran tactile (en bas)_

## 1.2 Choisir le système d'exploitation

Télécharger l'image disque à [https://www.raspberrypi.org/software/operating-systems/](https://www.raspberrypi.org/software/operating-systems/).

Choisir “Raspberry Pi OS with desktop”.

Ça doit être un fichier image avec l'extension .zip.

## 1.3 Installer le système d'exploitation

Insérer la carte mémoire SD dans le lecteur de carte SD connecté via USB

![2](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/2.JPG)

_Figure 2. : Lecteur de carte SD qui se connecte par USB_

Connecter le lecteur de carte SD via USB.

Utiliser balenaEtcher, qui peut être téléchargé à https://www.balena.io/etcher/

![3](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/3.JPG)

_Figure 3. : BalenaEtcher: choisir le fichier source du système d'exploitation_

![4](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/4.JPG)

_Figure 4. : BalenaEtcher: choisir le lecteur carte SD branché par USB avec la carte SD à l'intérieur_

![5](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/5.JPG)

_Figure 5. : BalenaEtcher: commencer l'installation du système d'exploitation_

![6](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/6.JPG)

_Figure 6. : BalenaEtcher: attendre pour l'installation du système d'exploitation_

![7](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/7.JPG)

_Figure 7. : BalenaEtcher: installation du système d'exploitation terminée_

Retirer la carte SD du lecteur et la brancher sur le RapsberryPi.

## 1.4 RaspberryPi: Pour commencer

Insérer le système dans le derrière de l'écran.

Brancher le clavier et la souris.

Alimenter l'énergie du rapsberryPi (par l'écran).

![8](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/8.JPG)

_Figure 8. : cable d'alimentation RaspberryPi_

Attendez, l'écran peut afficher des lignes de code automatiques durant le premier démarrage (ne vous inquiétez pas). Attendez que la première fenete de configuration ouvre et permette de configuer le RapsberryPi:

-
    Change startup settings like country. Changez les paramètres de démmarage comme le pays.
-
    Si vous utilisez le clavier certifié de Rapsberry, choisir la configuration US; Autrement, choisir ses propres paramètres de clavier.
-
    Changer le mot de passe pour: amylior1234
-
    Connecter votre réseau local que vous utilisez votre connexion Internet avec (nécessaire).

À la fin de la configuration, vous pouvez vérifier que vous êtes connectés au bon réseau Wi-Fi.

![9](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/9.JPG)

_Figure 9. : Vérification du réseau Wi-Fi_

Vous pouvez aussi désactiver le Bluetooth pour économiser des ressources au niveau du RapsberryPi.

## 1.5 Logiciel de l'encodeur (à faire)

Télécharger le 

Vous devez installer les pilotes Phidget22 pour être en mesure à utiliser l'encodeur.

Deux alternatives pour les installer, une facile et l'autre moins facile (respectivement avec et sans un script automatique).

### 1.5.1 Avec un script

Utiliser le script nommé installEncoder.sh

Redémarrer le système pour activer la modification et retourner à l'écran. 

### 1.5.2 Avec le terminal de commandes

Ouvrir un nouveau terminal avec Ctrl+shift+T ou cliquer sur le bouton de la barre de menu.

![10](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/10.JPG)

_Figure 10. : Bouton pour ouvrir un nouveau terminal_

Un terminal s'ouvre

Installer les pilotes et librairies Phidget nécessaires.

Installer les pilotes USB:

`sudo apt-get install libusb-1.0-0-dev -y`

Installer les pilotes Phidget22:

`wget https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22.tar.gz`

`mkdir libphidget`

`tar -xf libphidget22.tar.gz -C libphidget`

`cd libphidget/libphidget22*`

`./configure`

`make`

`sudo make install`

`sudo cp plat/linux/udev/99-libphidget22.rules /etc/udev/rules.d`

`cd ../..`

`rm -R libphidget`

`rm libphidget22.tar.gz`


Installer les pilotes Phidget22 pour python3:

`sudo pip3 install Phidget22`

Redémarrer le système pour conserver les modifications.

### 1.5.3 Fichiers Config

Si vous avez installé Mosquitto, s'assurer d'avoir les paramètres suivants dans le fichier `config.cfg`.

![11](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/11.JPG)

_Figure 11. : Paramètres dans config.cfg_

Si Mosquitto n'est pas installé, vous pouvez laisser vides ces paramètres. 

## 1.6 Régler l'orientation de l'écran tactile

Si l'écran taction est de haut en bas en conformité avec l'orientation avec le boitier, il y a deux façons de faire tourner l'écran, la facile et la moins facile (respectivement avec et sans un script automatique). 

### 1.6.1 Avec un script

utiliser le script nommé `install_OS/install_rotate_lcd.sh`

Redémarrer le système pour activer la modification et retourner l'écran. 

### 1.6.2 Avec le terminal de commandes

Ouvrir un nouveau terminal avec `Ctrl+shift+T` ou cliquer sur le bouton de la barre de menu.

![12](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/12.JPG)

_Figure 12. : Bouton pour ouvrir un nouveau terminal_

Un terminal s'ouvre.

![13](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/13.JPG)

_Figure 13. : Nouveau terminal_

Écrire la commande suivante: `sudo nano /boot/config.txt` et appuyer sur `ENTER`.

Descendre en bas du fichier et ajouter: `lcd_rotate=2`.

![14](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/14.JPG)

_Figure 14. : modification de /boot/config.txt_

Puis appuyer `Ctrl+s` (pour sauvegarder) et puis `Ctrl+x` (pour quitter)

Pour redémarrer, écrire `sudo reboot` puis appuyer sur `ENTER`.

## 1.7 Installer VNC (optionner mais recommandé)

VNC est utile pour contrôler à distance le bureau RaspberryPi.

### 1.7.1 Sur le RaspberryPi

Ouvrir l'installateur de logiciels du RaspberryPi.

![15](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/15.JPG)

_Figure 15. : Ouvrir l'installateur de logiciels du RaspberryPi_

Choisir _VNC viewer_ et appliquer pour l'installer.

![16](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/16.JPG)

_Figure 16. : Choisir VNC Viewer and appliquer_

Normalement, ça va installer VNC sans erreur. 

Vous pouvez regarder l'installation et l'adresse IP en cliquant sur le bouton VNC sur la barre de menu. 

![17](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/17.JPG)

_Figure 17. Le bouton VNC sur la barre de menu_

![18](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/18.JPG)

_Figure 18. : Fenêtre de VNC viewer et l'adresse IP_

### 1.7.2 À partir de l'ordinateur

-
    Télécharger VCN viewer: [https://www.realvnc.com/fr/connect/download/viewer/](https://www.realvnc.com/fr/connect/download/viewer/).
-
    L'installer et l'ouvrir.
-
    Ajouter une nouvelle connexion.
-
    Ajouter l'adresse IP de VNC de comme c'est écrit su la fenêtre VNC du RaspberryPi.
-
    Ajouter un nom pour se souvenir du Raspberry comme “Réseau de l'encodeur” (optionnel).
-
    Ouvrir la connexion, la première fois, ça peut demander d'ajouter la SSH, acceptez, utiliser _Username : “`pi`”_ et _Password : “`amylior1234`”_

## 1.8 Installer Mosquitto (optionnel mais recommandé)

Mosquitto est utile pour facilier l'enregistrement des données de l'encodeur avec une fréquence d'échantillonage élevée.

Il y a deux alternatives pour l'installer, celle facile et celle moins facile (respectivement avec et sans un script automatique).

### 1.8.1 Avec un script

Utiliser le script nommé `install_OS/installMosquitto.sh`

Redémarrer le système n'est pas nécessaire.

### 1.8.2 Avec le terminal de commandes

Ouvrir un nouveau terminal avec`Ctrl+shift+T` ou cliquer sur le bouton de la barre de menu

![19](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/19.JPG)

_Figure 19. : Bouton pour ouvrir un nouveau terminal_

Utiliser la commande:

`sudo apt update`

`sudo apt install -y mosquitto mosquitto-clients`

![20](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/20.JPG)

_Figure 20. : Un terminal avec la commande d'installation_

Activer le service avec: `sudo systemctl enable mosquitto.service`

![21](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/21.JPG)

_Figure 21. : Un terminal avec la commande pour activer le service_

Vérifier que Mosquitto est bien installé avec la commande: `mosquitto -v`

![22](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/22.JPG)

_Figure 22. : Un terminal avec la commande de vérification de Mosquitto_

**Note**: parfois la commande `mosquitto -v` génère un message d'avertissement disant: “Error: Address already in use“. Ce messgae signifie que que Mosquitto est en train de fonctionner, donc ne pas s'inquiéter par rapport à ça.

## 1.9 Installer le point d'accès (optionner mais recommandé)

Le Point d'Accès est utile pour se connecter par Wi-Fi au RapsberryPi quand il n'y a pas de réseau disponible. 

Il y a deux alternatives pour l'installer, la facile et la moins facile (respectivement avec et sans un script automatique).

### 1.9.1 Avec un script

Utiliser le script `install_OS/install_accessPoint.sh`

Redémarrer le système pour activer la modification.

### 1.9.2 With command line

Ouvrir un nouveau terminal `Ctrl+shift+T` ou cliquer sur le bouton de la barre de menu.

![23](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/23.JPG)

_Figure 23. : Bouton pour ouvrir un nouveau terminal_

Cette méthode est basée sur [w1]

#### 1.9.2.1 Installer le logiciel

Commencer avec la commande : `sudo apt install -y hostapd`

![24](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/24.JPG)

_Figure 24. : Terminal avec la commande pour installer hostapd_

Puis activer le service hostapd avec:

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

![25](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/25.JPG)

_Figure 25. : Terminal avec la commande pour activer hostapd_

Installer dnsmask avec: `sudo apt install dnsmasq`

![26](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/26.JPG)

_Figure 26. : Terminal avec la commande pour installer dnsmask_

Puis installer iptables avec: `sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent`

![27](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/27.JPG)

_Figure 27. : Terminal avec la commande pour installer iptables_

#### 1.9.2.2

`sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.wifi`

`sudo nano /etc/dhcpcd.conf`

Ça va ouvrir un fichier. Descendre en bas du fichier at ajouter:

    interface wlan0      
        static ip_address=192.168.4.1/24
        nohook wpa_supplicant

![28](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/28.JPG)

_Figure 28. : Terminal avec le fichier modifié dhcpcd.conf_

`Ctrl+s` et puis `Ctrl+x`

sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.AC

Il y a maintenant deux fichiers: `/etc/dhcpcd.conf.wifi` et `/etc/dhcpcd.conf.AC`. Ils vont être utilisés pour activer et désactiver le point d'accès.

**Note**: quand le point d'accès est actif, le RaspberryPi n'a plus accès à Internet ou au réseau Wi-Fi.

#### 1.9.2.3 Configurer le dnsmask avec:

`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`

`sudo nano /etc/dnsmasq.conf`

Ça a ouvert un fichier. Descendre en bas du fichier et ajouter:

    interface=wlan0 # Listening interface
    dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h
                    # Pool of IP addresses served via DHCP
    domain=wlan     # Local wireless DNS domain
    address=/gw.wlan/192.168.4.1
                    # Alias for this router

![29](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/29.JPG)

_Figure 29. : Temrinal avec le fichier dnsmask.conf modifié_

`Ctrl+s` et puis `Ctrl+x`

`sudo rfkill unblock wlan`

#### 1.9.2.4 Configurer hostapd

`sudo nano /etc/hostapd/hostapd.conf`

Ça a ouvrer un fichier. Descendre en bas du fichier et ajouter et modifier comme suit:

    country_code=CA
    interface=wlan0
    ssid=PiEncoder
    hw_mode=g
    channel=7
    macaddr_acl=0
    auth_algs=1
    ignore_broadcast_ssid=0
    wpa=2
    wpa_passphrase=amylior1234
    wpa_key_mgmt=WPA-PSK
    wpa_pairwise=TKIP
    rsn_pairwise=CCMP

Noter la ligne `ssid=PiEncoder`: ça configure le nom du point d'accès.

Noter la ligne `wpa_passphrase=amylior1234`: ça configure le mot de passe du point d'accès.

Noter la ligne `country_code=CA`: ça configure l'ordinateur pout utiliser les fréquences sans fil correctes au Royaume-Uni. Adapter cette ligne et spécifier le code ISO composé de deux lettes pour votre pays. Voir Wikipédia pour une liste des codes ISO 3166-1 à deux lettres.

![30](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/30.JPG)

_Figure 30. : Terminal le fichier hostapd.conf édité_

Vous pouvez maintenant vous connecter via le point d'accès du rapsberryPI comme sur n'importe quel réseau Wi-Fi. (ATTENTION, la connexion internet n'est pas partagée via le point d'accès).

### 1.9.3 Raccourci sur le bureau

Quand tout est OK, vous pouvez copier sur le bureau les fichiers:

`install_OS/activate_accessPoint.sh`

et

`install_OS/desactivate_accessPoint.sh`

![31](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/31.JPG)

_Figure 31. : le bureau du RaspberryPi avec les raccourcis pour contrôler le point d'accès_

Vous pouvez maintenant redémarrer le système.

Au redémarrage, le Wi-Fi est désactivé et le point d'accès est activé. Vous pouvez voir le point d'accès du RaspberryPi sur es réseaux disponible sur votre ordinateur ou téléphone.

Pour activer le Wi-Fi, utiliser le raccourci d'activation. Pour activer le point d'accès, utiliser le raccourci de désactivation.