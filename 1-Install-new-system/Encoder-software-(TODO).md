## 1.5 Encoder software (TODO)

Download the

You need to install the Phidget22 drivers to be able to use the encoder.

Two ways to install, the easy one and less easy (respectively with and without automatic script).

### 1.5.1 With script

Use the script named installEncoder.sh

Reboot the system to activate the modification and return the screen.

### 1.5.2 With command line

Open a new terminal with Ctrl+shift+T or click on the menu bar button

![10](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/10.JPG)

_Figure 10. : Button to open a new terminal_

A terminal must open

Install Phidget needed drivers and libraries

Install USB drivers:

```shell
sudo apt-get install libusb-1.0-0-dev -y
```

Install Phidget22 drivers:

```shell
wget https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22.tar.gz
```

```Shell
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


Install Phidget22 for python3:

```shell
sudo pip3 install Phidget22
```

You can reboot the system to applied changes.

### 1.5.3 Config files

If you have installed Mosquitto, be sure to have the following parameters in the file `config.cfg`.

![11](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/11.JPG)

_Figure 11. : Parameters in config.cfg_

If Mosquito is not installed, you can let empty those parameters.