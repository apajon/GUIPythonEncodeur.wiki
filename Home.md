- [Using the Encoder GUI Program](#using-the-encoder-gui-program)
  * [Introduction](#introduction)
  * [Pulse protocol](#pulse-protocol)
    + [1 - Install new system](#1---install-new-system)
      - [1.1 Touchscreen display](#11-touchscreen-display)
      - [1.2 Choose the OS](#12-choose-the-os)
      - [1.3 Install the OS](#13-install-the-os)
      - [1.4 RaspberryPi: First start](#14-raspberrypi--first-start)
      - [1.5 Encoder software (TODO)](#15-encoder-software--todo-)
        * [1.5.1 With script](#151-with-script)
        * [1.5.2 With command line](#152-with-command-line)
        * [1.5.3 Config files](#153-config-files)
      - [1.6 Set touchscreen orientation](#16-set-touchscreen-orientation)
        * [1.6.1 With script](#161-with-script)
        * [1.6.2 With command line](#162-with-command-line)
      - [1.7 Install VNC (optional but recommended)](#17-install-vnc--optional-but-recommended-)
          + [1.7.1 On the Raspberry](#171-on-the-raspberry)
        * [1.7.2 On your computer](#172-on-your-computer)
      - [1.8 Install Mosquitto (optional but recommended)](#18-install-mosquitto--optional-but-recommended-)
        * [With script](#with-script)
        * [With command line](#with-command-line)
      - [1.9 Install access point (optional but recommended)](#19-install-access-point--optional-but-recommended-)
        * [1.9.1 With script](#191-with-script)
        * [1.9.2 With command line](#192-with-command-line)
          + [1.9.2.1 Install the software](#1921-install-the-software)
          + [1.9.2.2](#1922)
          + [1.9.2.3 Configure the dnsmask with:](#1923-configure-the-dnsmask-with-)
          + [1.9.2.4 Configure hostapd](#1924-configure-hostapd)
        * [1.9.3 Shortcut on Desktop](#193-shortcut-on-desktop)
  * [2 Use the Encoder software](#2-use-the-encoder-software)
    + [2.1 Start the recording software](#21-start-the-recording-software)
    + [2.2 Connection to the encoder](#22-connection-to-the-encoder)
    + [2.3 Displayed measures](#23-displayed-measures)
  * [The displayed measures, all in the tab _Connexion_, in order from top to bottom are:](#the-displayed-measures--all-in-the-tab--connexion---in-order-from-top-to-bottom-are-)
    + [2.4 Record data](#24-record-data)
    + [2.5 Reset distance](#25-reset-distance)
    + [2.6 Data interval](#26-data-interval)
    + [2.7 Data log](#27-data-log)
      - [2.7.1 Format file](#271-format-file)
      - [2.7.2 Filename](#272-filename)
      - [2.7.3 Folder](#273-folder)
    + [2.8 Quick plot](#28-quick-plot)
    + [2.9 Language](#29-language)
    + [2.10 Color settings](#210-color-settings)
      - [2.10.1 Clear mode](#2101-clear-mode)
      - [2.10.2 Dark mode](#2102-dark-mode)
      - [2.10.3 Personnalisable background color](#2103-personnalisable-background-color)
      - [2.10.4 Personnalisable text color](#2104-personnalisable-text-color)
    + [2.11 Font setting](#211-font-setting)
      - [2.11.1 Font](#2111-font)
      - [2.11.2 Default font](#2112-default-font)
    + [2.12 Help Menu](#212-help-menu)
      - [2.12.1 About](#2121-about)
      - [2.12.2 Help online](#2122-help-online)
  * [Nétographie:](#n-tographie-)
  * [Annexes](#annexes)
    + [Script installEncoder.sh](#script-installencodersh)
    + [script installMosquitto.sh](#script-installmosquittosh)
    + [script install_rotate_lcd.sh](#script-install-rotate-lcdsh)
    + [script install_accessPoint.sh](#script-install-accesspointsh)
    + [script activate_accessPoint.sh](#script-activate-accesspointsh)
    + [script desactivate_accessPoint.sh](#script-desactivate-accesspointsh)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Using the Encoder GUI Program


## Introduction
This program, written in Python, allows us to use the encoder simply. We designed the graphic interface to make it friendly to use, and highly customizable. 

## Pulse protocol

### 1 - Install new system 
#### 1.1 Touchscreen display
Connect the RaspberryPi to the official touchscreen.

![1](https://github.com/apajon/GUIPythonEncodeur/blob/f738b070a56b26b4eb2fb8a3b9175f67f15b2ff4/_IMAGES%20DOCUMENTATION/1.JPG)

_Figure 1. : RaspberryPi 4 (upside) connected to the touchscreen (downside)_

#### 1.2 Choose the OS
Download image at [https://www.raspberrypi.org/software/operating-systems/](https://www.raspberrypi.org/software/operating-systems/).

Choose “Raspberry Pi OS with desktop”.

It must be an image file with .zip extension.

#### 1.3 Install the OS

Insert the SD memory card in the SD card reader USB dongle.

![2](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/2.JPG)

_Figure 2. : USB SD card reader_

Plug the USB dongle in your computer.

Use balenaEtcher, download at https://www.balena.io/etcher/

![3](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/3.JPG)

_Figure 3. : BalenaEtcher: choose the OS source file_

![4](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/4.JPG)

_Figure 4. : BalenaEtcher: choose the USB SD card reader with the SD card_

![5](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/5.JPG)

_Figure 5. : BalenaEtcher: start the Os installation_

![6](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/6.JPG)

_Figure 6. : BalenaEtcher: wait for the OS installation_

![7](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/7.JPG)

_Figure 7. : BalenaEtcher: Os installation finished_

Get back the SD card from the USB dongle and plug into the RaspberryPi

#### 1.4 RaspberryPi: First start

Put the system in the screen box.

Plug the keyboard and the mouse.

Powered the energy raspberry (not the screen).

![8](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/8.JPG)

_Figure 8. : RaspberryPi power plug_

Wait, the screen may display automatic code line during the first start (don’t be afraid).
Wait for the first startup configuration windows to open and allow to configure the
Raspberry :

-
    Change startup settings like country.
-
    If you use the Raspberry official keyboard, choose US keyboard; Otherwise, choose your own keyboard setting.
-
    Change password to: amylior1234
-
    Connect to local network you will be using with internet connection (Needed).

At the end of the configuration, you can verify that you are connected to the right Wi-Fi
network.

![9](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/9.JPG)

_Figure 9. : Wi-Fi network verification_

You can also turn off the Bluetooth to save resources from the raspberry.

#### 1.5 Encoder software (TODO)

Download the

You need to install the Phidget22 drivers to be able to use the encoder.

Two ways to install, the easy one and less easy (respectively with and without automatic script).

##### 1.5.1 With script

Use the script named installEncoder.sh

Reboot the system to activate the modification and return the screen.

##### 1.5.2 With command line

Open a new terminal with Ctrl+shift+T or click on the menu bar button

![10](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/10.JPG)

_Figure 10. : Button to open a new terminal_

A terminal must open

Install Phidget needed drivers and libraries

Install USB drivers:

`sudo apt-get install libusb-1.0-0-dev -y`


Install Phidget22 drivers:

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


Install Phidget22 for python3:

`sudo pip3 install Phidget22`

You can reboot the system to applied changes.

##### 1.5.3 Config files

If you have installed mosquitto be sure to have the following parameters in the file `config.cfg`.

![11](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/11.JPG)

_Figure 11. : Parameters in config.cfg_

If mosquito is not installed, you can let empty those parameters.

#### 1.6 Set touchscreen orientation

If the touchscreen is upside-down with respect to the box case orientation, there are two ways to rotate the screen, the easy one and less easy (respectively with and without automatic script).

##### 1.6.1 With script

Use the script named `install_OS/install_rotate_lcd.sh`

Reboot the system to activate the modification and return the screen.

##### 1.6.2 With command line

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

#### 1.7 Install VNC (optional but recommended)

VNC is useful to remote control the Desktop of the RaspberryPi.

###### 1.7.1 On the Raspberry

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

##### 1.7.2 On your computer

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

#### 1.8 Install Mosquitto (optional but recommended)

Mosquitto is useful to facilitate the recording of Encoder data with a high sampling frequency.

Two way to install, the easy one and less easy (respectively with and without automatic script).

##### With script

Use the script named `install_OS/installMosquitto.sh`

Reboot the system is not required.

##### With command line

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

#### 1.9 Install access point (optional but recommended)

The Access point is useful to connect via Wi-Fi to the RaspberryPi when no network is available.

Two ways to install, the easy one and less easy (respectively with and without automatic script).

##### 1.9.1 With script

Use the script named `install_OS/install_accessPoint.sh`

Reboot the system to activate the modification.

##### 1.9.2 With command line

Open a new terminal with `Ctrl+shift+T` or click on the menu bar button.

![23](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/23.JPG)

_Figure 23. : Button to open a new terminal_

This method is based on [w1]

###### 1.9.2.1 Install the software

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

###### 1.9.2.2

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

###### 1.9.2.3 Configure the dnsmask with:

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

###### 1.9.2.4 Configure hostapd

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

##### 1.9.3 Shortcut on Desktop

When everything is OK, you can copy on the Desktop the files:

`install_OS/activate_accessPoint.sh`

and

`install_OS/desactivate_accessPoint.sh`

![31](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/31.JPG)

_Figure 31. : RaspberryPi desktop with access point control shortcuts_

You can now reboot the system.

At reboot, the Wi-Fi is deactivated and the access point is activated. You can see the Raspberry access point on your computer or smartphone available Wifi.

To activate the Wi-Fi, use the activate shortcut. To activate access point, use deactivate shortcut.

## 2 Use the Encoder software

### 2.1 Start the recording software

Normally you have an `Encoder_Control` folder on the desktop, open it.

![32](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/32.JPG)

_Figure 32. : RaspberryPi desktop with access point control shortcuts_

You have an `Encoder_Control_GUI` executable. Execute it.

![33](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/33.JPG)

_Figure 33. : Encoder_Control folder_

The RaspberryPi will ask how to execute the software. Select Execute (without terminal).

**Note**: Execute with terminal can give additional information but is mainly for debug.

![34](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/34.JPG)

_Figure 34. : RaspberryPi desktop with access point control shortcuts_

As the software is a bundle in one file, it may take time to execute. Be patient!

![35](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/35.JPG)

_Figure 35. : Main GUI of the Encoder software_

### 2.2 Connection to the encoder

Click on _Connect_, in the tab _Connexion_ and a message _Connection succeed_ will appear.

_![36](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/36.jpg)_

_Figure 36. : Main GUI of the Encoder software with succeeded connection_

If nothing appears or a failed connection, try:

– Unplug/plug the encoder.

– Go back to section the section Encoder software and install again.

– Contact the developer: adrien.pajon@gmail.com.

If everything goes well, if you move the encoder wheel, you will see the displaying numbers related to measures.

Click on `Disconnect` will disconnect the Encoder.

### 2.3 Displayed measures

The displayed measures, all in the tab _Connexion_, in order from top to bottom are:
-
    Time recording: in second, display the duration from the software opening
-
    Position Change: the number of impulses detected by the encoder during the last time interval with a duration represented by Time Change.
-
    Time Change: in milliseconds, the time interval since the last time impulse where counted, related to Position Change
-
    Distance: in decimeters, the total absolute recorded distance measured by the encoder, forward and backward. Distance is only visual and is not recorded.

The frame rate (FPS) of display is 10 Hz, even if the measure sampling frequency is higher, because higher FPS is too quick to be observable by humans.

![37](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/37.jpg)

_Figure 37. : Main GUI of the Encoder software with measures from the Encoder_

### 2.4 Record data

Clicking on the _Register_ checkbox, in the tab _Connexion_, starts the recording of measures in a data log file.

![38](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/38.jpg)

_Figure 38. : Main GUI with Register checkbox_

A message box will alert that the recording session has begun.

![39](https://github.com/apajon/GUIPythonEncodeur/blob/63555a6eb147f0d98f9cfbcde0f7cf748c96ecbe/_IMAGES%20DOCUMENTATION/39.jpg)

_Figure 39. : Main GUI with alert of recording session started_

When the measures are recorded, the checkbox is checked and the slider is on the right place (the slider is only visual)

![40](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/40.jpg)

_Figure 40. : Main GUI when measured are recorded_

Clicking on the Register checkbox will stop the recording of measures in the data log file and a message box will alert that the recording session has stopped.

![41](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/41.jpg)

_Figure 41. : Main GUI with alert of recording session stopped_

### 2.5 Reset distance

The Reset distance button, in the tab _Connexion_, reset the displayed Distance to 0.

**Note**: the displayed Distance is only visual and not recorded in the data log file.

![42](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/42.jpg)

_Figure 42. : Main GUI of the Encoder software to reset Distance measures_

### 2.6 Data interval

In the Data interval section, in the tab _Options_ you can select the minimal sampling period of counted impulse in milliseconds.

![43](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/43.jpg)

_Figure 43. : Main GUI of the Encoder software with Data Interval section_

**Note**: This value does not influence the data display framerate.

**Note**: The last saved value is used even if it is not the value written at the start of the system.

**Note**: The min-max possible values are blocked. Check in `config.cfg` file in section `[encoder]` the value of `minivaluedataint `and `maxvaluedataint`. They must follow the encoder specifications.

![44](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/44.JPG)

_Figure 44. : Settings in config.cfg file of the min-max Data interval_

### 2.7 Data log

#### 2.7.1 Format file

The data logs are recorded in a text file (.txt) in CSV format.

The first line is the header column of the CSV format and the column delimiter is “, “.

**Note**: don’t forget the space after the comma in the column delimiter.

![45](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/45.JPG)

_Figure 45. : Example of data log file_

The recorded data are:

– TimeRecording: in second, the duration from the software opening.

– PositionChange: the number of impulses detected by the encoder during the last time interval with a duration represented by TimeChange.

– TimeChange: in milliseconds, the time interval since the last time impulse where counted, related to PositionChange.

– IndexTriggered: I don’t know what it is exactly since I have used it. Check Phidget22 documentation for more information.

#### 2.7.2 Filename

You can choose the filename with _File_, in the tab _Options_.

![46](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/46.jpg)

_Figure 46. : Main GUI of the Encoder software to choose filename_

**Note**: The filename is automatically incremented starting with 00 when starting the data recording. The file created with filename “XXXX_” are like: XXXX_00.txt, XXXX_01.txt, XXX_02.txt, …

**Note**: The last saved filename is used even if it is not the filename written at the start of the system.

#### 2.7.3 Folder

You can choose the folder path with _Directory_, in the tab _Options_. The folder path is where the datas are saved in log files. The folder is automatically created if needed.

![47](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/47.jpg)

_Figure 47. : Main GUI of the Encoder software to choose filename_

**Note**: if you use “./” at the start of the folder name, the folder will be in the same folder of the software.

**Note**: if you only use “./” as a folder name, the data log file will be directly in the folder containing the software.

**Note**: don’t forget to put a “/”at the end of the folder name. if not, the folder name will be used and you will obtain:

– Folder name: “./YYYY”

– File name: “XXXX”

– Resulting filename “YYYYXXXX_00.txt”

**Note**: The last saved folder path is used even if it is not the folder path written at the start of the system.

### 2.8 Quick plot

Clicking on the button _Graph_, in the tab _Graph_ will display the plot from the last data log file.

![48](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/48.jpg)

_Figure 48. : Main GUI of the Encoder software to choose filename_

A new window will open with graph and plot based on the last data log file with:

– The name of the data log file used for the plot is readable in the title of the graph.

– The absciss represents the timeline of the recorded data in s.

– The recorded velocity (blue) in m/s is plotted with its scale on the left side.

– The recorded position (red) in m is plotted with its scale on the right side.

![49](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/49.JPG)

_Figure 49. : Example of data log plotting_

**Note**: The data log file used to plot the data is based on the last saved folder path + filename.

**Note**: The plot search for the last of consecutive data log files. Which means that if you have (for example) files from 00 to 05 but the 04 is missing, the 03 will be plotted.

**Note**: You need to close the plot window before accessing the main GUI.

### 2.9 Language

You can choose the language you want the text in the software to be displayed. To do that, select in the menu bar _Display_, then _Language_, and you can choose between English (ENG) and French (FR).

![50](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/50.jpg)

_Figure 50. : How to change the language_

Note: When you chose the application, the language setting is saved when you re-open it.

### 2.10 Color settings

We have designed this application to be customizable. The user can personalize it to be like he wants.

#### 2.10.1 Clear mode

The clear mode is mostly made of white and light tones, and the text is black. To choose it, select in the menu bar _Display_, then _Color_, then _Clear mode_ (`CTRL `+ `C`).

![51](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/51.jpg)

_Figure 51. : How to change the colors to the clear mode_

![52](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/52.jpg)

_Figure 52. : The clear mode_

#### 2.10.2 Dark mode

The clear mode is mostly made of darkened grey tones, and the text is black. To choose it, select in the menu bar _Display_, then _Color_, then _Dark mode_ (`CTRL `+ `S`).

![53](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/53.jpg)

_Figure 53. : How to change the colors to the dark mode_

![54](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/54.jpg)

_Figure 54. : The dark mode_

#### 2.10.3 Personnalisable background color

To choose the background color, select in the menu bar _Display_, then _Color_, then _Choose a background color_ (`CTRL `+ `P`). A new tab with a color dialog will appear, in which you can choose the color you want for the background.

![55](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/55.jpg)

_Figure 55. : How to choose custom a background color_

![56](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/56.jpg)

_Figure 56. : The Color dialog_

![57](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/57.jpg)

_Figure 57. : An example of custom background color_

#### 2.10.4 Personnalisable text color

To choose the text color, select in the menu bar _Display_, then _Color_, then _Choose a text Color_ (`CTRL `+ `Q`). A new tab with a color dialog will appear, in which you can choose the color you want for the text.

![58](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/58.jpg)

_Figure 58. : How to choose custom a text color_

![59](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/59.jpg)

_Figure 59. : The color dialog_

![60](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/60.jpg)

_Figure 60. : An example of a custom text color_

### 2.11 Font setting

#### 2.11.1 Font

To choose the font of the text, select in the menu bar _Display_, then _Modify font_, then _Font_ (`CTRL `+ `M`). A new tab with a font dialog will appear, in which you can choose different parameters for the text like the font, its size and some styling.

![61](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/61.jpg)

_Figure 61. : How to choose a custom font_

![62](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/62.jpg)

_Figure 62. : The Font dialog_

![63](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/63.jpg)

_Figure 63. : An example of a custom font_

#### 2.11.2 Default font

To reset the font parameters of the text to the default ones, select in the menu bar _Display_, then _Modify font_, then _Default font_ (`CTRL `+ `D`). These default parameters are the _MS Shell Dlg 2_ font at the size 8.

![64](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/64.jpg)

_Figure 64. : How to reset the font to the default one_

![65](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/65.jpg)

_Figure 65. : The default font_

### 2.12 Help Menu

#### 2.12.1 About
If the user wants to see who participated in the development of this application, he can select in the menu bar _Help_, then _About_. It will open the about tab, where there is some information. To do the same thing, he can only click on the about tab.

![66](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/66.jpg)

_Figure 66. : How to access the section about_

![67](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/67.jpg)

_Figure 67. : The section about_

#### 2.12.2 Help online
If the user wants to learn more about the application, he can select in the menu bar _Help_, then _Help online_. It will open an Internet page on the Git repo of this application: [https://github.com/apajon/GUIPythonEncodeur/](https://github.com/apajon/GUIPythonEncodeur/).

![68](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/68.jpg)

_Figure 68. : How to access to the Git repo_


## Nétographie:

[https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md](https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md)

## Annexes

### Script installEncoder.sh

    # Install phidget needed drivers and libraries
    echo "Install USB drivers"
    sudo apt-get install libusb-1.0-0-dev -y

    echo "Install Phidget22 drivers"
    wget
    https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22.tar.gz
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

    echo "Install Phidget22 for python3"
    sudo pip3 install Phidget22

    echo "Please REBOOT !!! to activate Phidget22 drivers"

### script installMosquitto.sh

    # Install Mosquitto
    echo "Install Mosquitto"
    sudo apt update
    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto.service
    mosquitto -v

### script install_rotate_lcd.sh

    # Rotate lcd screentouch if upside-down
    echo "install rotate lcd screen"
    sudo printf "\nlcd_rotate=2\n" >> /boot/config.txt
    echo "PLEASE, reboot to activate changes !!!"

### script install_accessPoint.sh

    #install hostapd
    echo "Install hostapd"
    sudo apt install -y hostapd
    sudo systemctl unmask hostapd
    sudo systemctl enable hostapd

    #install dnsmask
    echo "Install dnsmask"
    sudo apt install -y dnsmask

    #install iptables-persistent
    echo "Install iptables-persistent"
    sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptablespersistent

    #configure dhcpcd
    echo "Configure dhcpcd"
    #copy dhcpcd with wifi
    sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.wifi
    #add dhspcd configuration
    sudo printf "\ninterface wlan0\n\
    static ip_address=192.168.4.1/24\n\
    nohook wpa_supplicant\n" >> /etc/dhcpcd.conf
    #copy dhcpcd with AC
    sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.AC
    #copy shortcup to the Desktop
    sudo cp activate_accessPoint.sh /home/pi/Desktop/
    sudo cp desactivate_accessPoint.sh /home/pi/Desktop/

    #configure dsnmask
    echo "configure dsnmask"
    #copy original file
    sudo mv /etc/dnsmask.conf /etc/dsnmask.conf.orig
    #add dsn configuration
    sudo touch /etc/dnsmask.conf
    sudo printf "interface=wlan0 # Listening interface\n\
    dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h\n\
    # Pool of IP addresses served via DHCP\n\
    domain=wlan # Local wireless DNS domain\n\
    address=/gw.wlan/192.168.4.1\n\
    # Alias for this router\n" >> /etc/dnsmask.conf

    #kill wlan
    echo "Kill wlan"
    sudo rfkill unblock wlan

    #configure hostapd
    echo "Configure hostapd"
    touch /etc/hostapd/hostapd.conf
    sudo printf "country_code=CA\n\
    interface=wlan0\n\
    ssid=PiEncoder\n\
    hw_mode=g\n\
    channel=7\n\
    macaddr_acl=0\n\
    auth_algs=1\n\
    Adrien Pajon 4 8
    ignore_broadcast_ssid=0\n\
    wpa=2\n\
    wpa_passphrase=amylior1234\n\
    wpa_key_mgmt=WPA-PSK\n\
    wpa_pairwise=TKIP\n\
    rsn_pairwise=CCMP\n" >> /etc/hostapd/hostapd.conf

### script activate_accessPoint.sh

    echo "Activate Access Point"
    sudo cp /etc/dhcpcd.conf.AC /etc/dhcpcd.conf
    sudo systemctl enable hostapd.service
    sudo systemctl enable dnsmasq.service
    sudo reboot

### script desactivate_accessPoint.sh

    echo "Activate Access Point"
    sudo cp /etc/dhcpcd.conf.wifi /etc/dhcpcd.conf
    sudo systemctl disable hostapd.service
    sudo systemctl disable dnsmasq.service
    sudo reboot
















