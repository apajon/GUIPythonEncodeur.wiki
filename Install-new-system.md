- [1 - Install new system](#1---install-new-system)
  * [1.1 Touchscreen display](#11-touchscreen-display)
  * [1.2 Choose the OS](#12-choose-the-os)
  * [1.3 Install the OS](#13-install-the-os)
  * [1.4 RaspberryPi: First start](#14-raspberrypi--first-start)
  * [1.5 Encoder software (TODO)](#15-encoder-software--todo-)
    + [1.5.1 With script](#151-with-script)
    + [1.5.2 With command line](#152-with-command-line)
    + [1.5.3 Config files](#153-config-files)
  * [1.6 Set touchscreen orientation](#16-set-touchscreen-orientation)
    + [1.6.1 With script](#161-with-script)
    + [1.6.2 With command line](#162-with-command-line)
  * [1.7 Install VNC (optional but recommended)](#17-install-vnc--optional-but-recommended-)
    + [1.7.1 On the Raspberry](#171-on-the-raspberry)
    + [1.7.2 On your computer](#172-on-your-computer)
  * [1.8 Install Mosquitto (optional but recommended)](#18-install-mosquitto--optional-but-recommended-)
    + [1.8.1 With script](#181-with-script)
    + [1.8.2 With command line](#182-with-command-line)
  * [1.9 Install access point (optional but recommended)](#19-install-access-point--optional-but-recommended-)
    + [1.9.1 With script](#191-with-script)
    + [1.9.2 With command line](#192-with-command-line)
      - [1.9.2.1 Install the software](#1921-install-the-software)
      - [1.9.2.2](#1922)
      - [1.9.2.3 Configure the dnsmask with:](#1923-configure-the-dnsmask-with-)
      - [1.9.2.4 Configure hostapd](#1924-configure-hostapd)
    + [1.9.3 Shortcut on Desktop](#193-shortcut-on-desktop)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# 1 - Install new system 
## 1.1 Touchscreen display
Connect the RaspberryPi to the official touchscreen.

![1](https://github.com/apajon/GUIPythonEncodeur/blob/f738b070a56b26b4eb2fb8a3b9175f67f15b2ff4/_IMAGES%20DOCUMENTATION/1.JPG)

_Figure 1. : RaspberryPi 4 (upside) connected to the touchscreen (downside)_

## 1.2 Choose the OS
Download image at [https://www.raspberrypi.org/software/operating-systems/](https://www.raspberrypi.org/software/operating-systems/).

Choose “Raspberry Pi OS with desktop”.

It must be an image file with .zip extension.

## 1.3 Install the OS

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

## 1.4 RaspberryPi: First start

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

### 1.5.3 Config files

If you have installed mosquitto be sure to have the following parameters in the file `config.cfg`.

![11](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/11.JPG)

_Figure 11. : Parameters in config.cfg_

If mosquito is not installed, you can let empty those parameters.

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