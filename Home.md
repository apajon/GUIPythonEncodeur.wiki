# Using the encoder GUI program
## Introduction
This program, written in Python, allows us to use the encoder simply. We designed the graphic interface to make it friendly to use, and highly customisable. 

## Pulse protocol

### 1 - Install new system 
#### 1.1 Touchscreen display
Connect the rapsberry Pie to the official touchscreen.

[IMAGE]

#### 1.2 Choose the OS
Download image at [https://www.raspberrypi.org/software/operating-systems/](https://www.raspberrypi.org/software/operating-systems/).

Choose “Raspberry Pi OS with desktop”

It must be an image file with .zip extension.

#### 1.3 Install the OS

Insert the SD memory card in the SD card reader usb dongle.

[IMAGE]

Plug the usb dongle in your computer.

Use balenaEtcher, download at https://www.balena.io/etcher/

[IMAGE]

[IMAGE]

[IMAGE]

[IMAGE]

[IMAGE]

Get back the SD card from the usb dongle and plug into the Raspberry Pie

#### 1.4 Raspberry Pie: First start

Put the system in the screen box.

Plug the keyboard and the mouse.

Powered the energy raspberry (not the screen).

[IMAGE]

Wait, the screen may display automatic code line during the first start (don’t be afraid).
Wait for the first startup configuration windows to open and allow to configure the
Raspberry :

– Change startup settings like country.

– If you use the Raspberry official keyboard, choose US keyboard; Otherwise,
choose your own keyboard setting

– Change password to: amylior1234

– Connect to local network you will be using with internet connection (Needed).

At the end of the configuration, you can verify that you are connected to the right wifi
network.

[IMAGE]

You can also turn off the bluetooth to save ressources from the raspberry.

#### 1.5 Encoder software (TODO)

Download the

You need to install the Phidget22 drivers to be able to use the encoder.

Two way to install, the easy one and less easy (respectively with and without automatic
script).

##### 1.5.1 With script

Use the script named installEncoder.sh

Reboot the system to activate the modification and return the screen.

##### 1.5.2 With command line

Open a new terminal with Ctrl+shift+T or click on the menu bar button

[IMAGE]

A terminal must open

Install phidget needed drivers and libraries

Install usb drivers:

sudo apt-get install libusb-1.0-0-dev -y


Install Phidget22 drivers:

wget https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22.tar.gz

mkdir libphidget

tar -xf libphidget22.tar.gz -C libphidget

cd libphidget/libphidget22*

./configure

make

sudo make install

sudo cp plat/linux/udev/99-libphidget22.rules /etc/udev/rules.d

cd ../..

rm -R libphidget

rm libphidget22.tar.gz


Install Phidget22 for python3

sudo pip3 install Phidget22

You can reboot the system to applied changes

##### 1.5.3 Config files

If you have installed mosquitto be sure to have the following parameters in the file

config.cfg





















## Customisation

## 