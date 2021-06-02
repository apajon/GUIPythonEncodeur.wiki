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

Si Mosquitto n'est pas installé, vous pouvez laisser vide ces paramètres. 

## 1.6 Set touchscreen orientation

If the touchscreen is upside-down with respect to the box case orientation, there are two ways to rotate the screen, the easy one and less easy (respectively with and without automatic script).

### 1.6.1 With script

Use the script named `install_OS/install_rotate_lcd.sh`

Reboot the system to activate the modification and return the screen.

### 1.6.2 With command line

Open a new terminal with `Ctrl+shift+T` or click on the menu bar button

![12](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/12.JPG)

_Figure 12. : Button to open a new terminal_

A terminal must open.

![13](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/13.JPG)

_Figure 13. : new terminal_

Write the following command: `sudo nano /boot/config.txt` then press `ENTER`.

Scroll down to the end of the file and add: `lcd_rotate=2`.

![14](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/14.JPG)

_Figure 14. : modification of /boot/config.txt_

Then press `Ctrl+s` (to save) and then `Ctrl+x` (to quit)

To reboot write `sudo reboot` press `ENTER`.

## 1.7 Install VNC (optional but recommended)

VNC is useful to remote control the Desktop of the RaspberryPi.

### 1.7.1 On the Raspberry

Open the Software installer of the RaspberryPi.

![15](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/15.JPG)

_Figure 15. : Open the Software installer of the RaspberryPi_

Select the VNC viewer and apply to install it.

![16](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/16.JPG)

_Figure 16. : Select VNC Viewer and apply_

Normally it will install VCN without error.

You can check the installation and IP address by clicking on the VNC button in the menu bar.

![17](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/17.JPG)

_Figure 17. VNC button in the Menu bar_

![18](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/18.JPG)

_Figure 18. : Window of VNC viewer and IP address_

### 1.7.2 On your computer

-
    Download VCN viewer: [https://www.realvnc.com/fr/connect/download/viewer/](https://www.realvnc.com/fr/connect/download/viewer/).
-
    Install and open it.
-
    Add a new connection.
-
    Add the VNC IP address from as written in the VNC window on the RaspberryPi.
-
    Add a name to remember the raspberry like “Encoder Network” (Optional).
-
    Open the connection, the first time it may ask to add the SSH, agree, and the use _Username : “`pi`”_ and _Password : “`amylior1234`”_

## 1.8 Install Mosquitto (optional but recommended)

Mosquitto is useful to facilitate the recording of Encoder data with a high sampling frequency.

Two way to install, the easy one and less easy (respectively with and without automatic script).

### 1.8.1 With script

Use the script named `install_OS/installMosquitto.sh`

Reboot the system is not required.

### 1.8.2 With command line

Open a new terminal with `Ctrl+shift+T` or click on the menu bar button

![19](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/19.JPG)

_Figure 19. : Button to open a new terminal_

Use the command:

`sudo apt update`

`sudo apt install -y mosquitto mosquitto-clients`

![20](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/20.JPG)

_Figure 20. : Terminal with install command_

Activate the service with: `sudo systemctl enable mosquitto.service`

![21](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/21.JPG)

_Figure 21. : Terminal with activation service command_

Verify that Mosquitto is well installed and running with: `mosquitto -v`

![22](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/22.JPG)

_Figure 22. : Terminal with verification command of mosquitto_

**Note**: sometimes the command Mosquitto -v prompts a warning message saying “Error: Address already in use“. That warning message means that your Mosquitto Broker is already running, so don’t worry about that.

## 1.9 Install access point (optional but recommended)

The Access point is useful to connect via Wi-Fi to the RaspberryPi when no network is available.

Two ways to install, the easy one and less easy (respectively with and without automatic script).

### 1.9.1 With script

Use the script named `install_OS/install_accessPoint.sh`

Reboot the system to activate the modification.

### 1.9.2 With command line

Open a new terminal with `Ctrl+shift+T` or click on the menu bar button.

![23](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/23.JPG)

_Figure 23. : Button to open a new terminal_

This method is based on [w1]

#### 1.9.2.1 Install the software

Begin with the command : `sudo apt install -y hostapd`

![24](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/24.JPG)

_Figure 24. : Terminal with command to install hostapd_

Then activate the hostapd service with:

`sudo systemctl unmask hostapd`

`sudo systemctl enable hostapd`

![25](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/25.JPG)

_Figure 25. : Terminal with command to activate hostapd_

Install dnsmask with: `sudo apt install dnsmasq`

![26](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/26.JPG)

_Figure 26. : Terminal with command to install dnsmask_

Then install iptables with : `sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent`

![27](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/27.JPG)

_Figure 27. : Terminal with command to install iptables_

#### 1.9.2.2

`sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.wifi`

`sudo nano /etc/dhcpcd.conf`

It must have open a file. Scroll down to the end and add:

    interface wlan0      
        static ip_address=192.168.4.1/24
        nohook wpa_supplicant

![28](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/28.JPG)

_Figure 28. : Terminal with edited file dhcpcd.conf_

`Ctrl+s` and then `Ctrl+x`

sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.AC

You now have two files: `/etc/dhcpcd.conf.wifi` and `/etc/dhcpcd.conf.AC`. They will be used to activate or disactivate the Access Point.

**Note**: when the Access Point is active, the Raspberry have no longer access to the internet or wifi network.

#### 1.9.2.3 Configure the dnsmask with:

`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`

`sudo nano /etc/dnsmasq.conf`

It must have open a file. Scroll down to the end and add:

    interface=wlan0 # Listening interface
    dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h
                    # Pool of IP addresses served via DHCP
    domain=wlan     # Local wireless DNS domain
    address=/gw.wlan/192.168.4.1
                    # Alias for this router

![29](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/29.JPG)

_Figure 29. : Terminal with edited file dnsmask.conf_

`Ctrl+s` and then `Ctrl+x`

`sudo rfkill unblock wlan`

#### 1.9.2.4 Configure hostapd

`sudo nano /etc/hostapd/hostapd.conf`

It must have opened a file. Scroll down to the end and add or modify as follows:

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

Note the line `ssid=PiEncoder`: it configures the access point name.

Note the line `wpa_passphrase=amylior1234`: it configures the access point password.

Note the line `country_code=CA`: it configures the computer to use the correct wireless frequencies in the United Kingdom. Adapt this line and specify the two-letter ISO code of your country. See Wikipedia for a list of two-letter ISO 3166-1 country codes.

![30](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/30.JPG)

_Figure 30. : Terminal with edited file hostapd.conf_

You can now connect via access point to the raspberryPi like on any Wi-Fi network. (WARNING, the internet connection is not shared via the access point).

### 1.9.3 Shortcut on Desktop

When everything is OK, you can copy on the Desktop the files:

`install_OS/activate_accessPoint.sh`

and

`install_OS/desactivate_accessPoint.sh`

![31](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/31.JPG)

_Figure 31. : RaspberryPi desktop with access point control shortcuts_

You can now reboot the system.

At reboot, the Wi-Fi is deactivated and the access point is activated. You can see the Raspberry access point on your computer or smartphone available Wifi.

To activate the Wi-Fi, use the activate shortcut. To activate access point, use deactivate shortcut.