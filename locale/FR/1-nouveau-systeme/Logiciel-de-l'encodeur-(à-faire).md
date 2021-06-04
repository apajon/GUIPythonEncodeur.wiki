## 1.5 Logiciel de l'encodeur (à faire)

Télécharger le 

Vous devez installer les pilotes Phidget22 pour être en mesure à utiliser l'encodeur.

Deux alternatives pour les installer, une facile et l'autre moins facile (respectivement avec et sans un script automatique).

### 1.5.1 Avec un script

Utiliser le script nommé installEncoder.sh

Redémarrer le système pour activer la modification et retourner à l'écran. 

### 1.5.2 Avec le terminal de commandes

Ouvrir un nouveau terminal avec `Ctrl+shift+T` ou cliquer sur le bouton de la barre de menu.

![10](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/10.JPG)

_Figure 10. : Bouton pour ouvrir un nouveau terminal_

Un terminal s'ouvre.

Installer les pilotes et librairies Phidget nécessaires.

Installer les pilotes USB:

```shell
sudo apt-get install libusb-1.0-0-dev -y
```

Installer les pilotes Phidget22:

```shell
wget https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22.tar.gz
```

```shell
mkdir libphidget
```

```shell
tar -xf libphidget22.tar.gz -C libphidget
```

```shell
cd libphidget/libphidget22*
```

```shell
./configure
```

```shell
make
```

```shell
sudo make install
```

```shell
sudo cp plat/linux/udev/99-libphidget22.rules /etc/udev/rules.d
```

```shell
cd ../..
```

```shell
rm -R libphidget
```

```shell
rm libphidget22.tar.gz
```

Installer les pilotes Phidget22 pour python3:

```shell
sudo pip3 install Phidget22
```

Redémarrer le système pour conserver les modifications.

### 1.5.3 Fichiers Config

Si vous avez installé Mosquitto, s'assurer d'avoir les paramètres suivants dans le fichier `config.cfg`.

![11](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/11.JPG)

_Figure 11. : Paramètres dans config.cfg_

Si Mosquitto n'est pas installé, vous pouvez laisser vides ces paramètres. 