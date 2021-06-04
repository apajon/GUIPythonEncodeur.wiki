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

Begin with the command : 

```Shell
sudo apt install -y hostapd
```

![24](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/24.JPG)

_Figure 24. : Terminal with command to install hostapd_

Then activate the hostapd service with:

```Shell
sudo systemctl unmask hostapd
```

```Shell
sudo systemctl enable hostapd
```

![25](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/25.JPG)

_Figure 25. : Terminal with command to activate hostapd_

Install dnsmask with: 

```Shell
sudo apt install dnsmasq
```

![26](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/26.JPG)

_Figure 26. : Terminal with command to install dnsmask_

Then install iptables with : 

```Shell
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent
```

![27](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/27.JPG)

_Figure 27. : Terminal with command to install iptables_

#### 1.9.2.2

```Shell
sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.wifi
```

```Shell
sudo nano /etc/dhcpcd.conf
```

It must have open a file. Scroll down to the end and add:

    interface wlan0      
        static ip_address=192.168.4.1/24
        nohook wpa_supplicant

![28](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/28.JPG)

_Figure 28. : Terminal with edited file dhcpcd.conf_

`Ctrl+s` and then `Ctrl+x`

```Shell
sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.AC
```

You now have two files: `/etc/dhcpcd.conf.wifi` and `/etc/dhcpcd.conf.AC`. They will be used to activate or disactivate the Access Point.

**Note**: when the Access Point is active, the Raspberry have no longer access to the internet or wifi network.

#### 1.9.2.3 Configure the dnsmask with:

```Shell
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
```

```Shell
sudo nano /etc/dnsmasq.conf
```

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

```Shell
sudo rfkill unblock wlan
```

#### 1.9.2.4 Configure hostapd

```Shell
sudo nano /etc/hostapd/hostapd.conf
```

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