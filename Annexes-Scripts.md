- [Annexes/Scipts](#annexes-scipts)
  * [Script installEncoder.sh](#script-installencodersh)
  * [Script installMosquitto.sh](#script-installmosquittosh)
  * [Script install_rotate_lcd.sh](#script-install-rotate-lcdsh)
  * [Script install_accessPoint.sh](#script-install-accesspointsh)
  * [Script activate_accessPoint.sh](#script-activate-accesspointsh)
  * [Script desactivate_accessPoint.sh](#script-desactivate-accesspointsh)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Annexes/Scipts

## Script installEncoder.sh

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

## Script installMosquitto.sh

    # Install Mosquitto
    echo "Install Mosquitto"
    sudo apt update
    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto.service
    mosquitto -v

## Script install_rotate_lcd.sh

    # Rotate lcd screentouch if upside-down
    echo "install rotate lcd screen"
    sudo printf "\nlcd_rotate=2\n" >> /boot/config.txt
    echo "PLEASE, reboot to activate changes !!!"

## Script install_accessPoint.sh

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

## Script activate_accessPoint.sh

    echo "Activate Access Point"
    sudo cp /etc/dhcpcd.conf.AC /etc/dhcpcd.conf
    sudo systemctl enable hostapd.service
    sudo systemctl enable dnsmasq.service
    sudo reboot

## Script desactivate_accessPoint.sh

    echo "Activate Access Point"
    sudo cp /etc/dhcpcd.conf.wifi /etc/dhcpcd.conf
    sudo systemctl disable hostapd.service
    sudo systemctl disable dnsmasq.service
    sudo reboot