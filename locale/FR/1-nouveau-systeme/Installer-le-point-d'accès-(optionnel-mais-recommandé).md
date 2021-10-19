## 1.9 Installer le point d'accès (optionnel mais recommandé)

Le Point d'accès est utile pour se connecter par Wi-Fi au RapsberryPi quand il n'y a pas de réseau disponible. 

Il y a deux alternatives pour l'installer, avec un script automatique ou bien avec les lignes de commande.

### 1.9.1 Avec un script automatique

Utiliser le script `install_OS/install_accessPoint.sh`

Redémarrer le système pour activer la modification.

### 1.9.2 Avec les lignes de commande

Ouvrir un nouveau terminal `Ctrl+shift+T` ou cliquer sur le bouton dans la barre de menu.

![23](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/23.JPG)

_Figure 23. : Bouton pour ouvrir un nouveau terminal_

Cette méthode est basée sur [w1]

#### 1.9.2.1 Installer le logiciel

Commencer avec la commande : 

```shell
sudo apt install -y hostapd
```

![24](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/24.JPG)

_Figure 24. : Terminal avec la commande pour installer hostapd_

Puis activer le service hostapd avec:

```shell
sudo systemctl unmask hostapd
```

```shell
sudo systemctl enable hostapd
```

![25](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/25.JPG)

_Figure 25. : Terminal avec la commande pour activer hostapd_

Installer dnsmask avec: 

```shell
sudo apt install dnsmasq
```

![26](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/26.JPG)

_Figure 26. : Terminal avec la commande pour installer dnsmask_

Puis installer iptables avec: 

```shell
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent
```

![27](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/27.JPG)

_Figure 27. : Terminal avec la commande pour installer iptables_

#### 1.9.2.2

```shell
sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.wifi
```

```shell
sudo nano /etc/dhcpcd.conf
```

Ceci ouvrira un fichier. Descendre au bas du fichier et ajouter :

```vim
interface wlan0      
    static ip_address=192.168.4.1/24
    nohook wpa_supplicant
```

![28](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/28.JPG)

_Figure 28. : Terminal avec le fichier modifié dhcpcd.conf_

`Ctrl+s` et puis `Ctrl+x`

```shell
sudo cp /etc/dhcpcd.conf /etc/dhcpcd.conf.AC
```

Il y a maintenant deux fichiers: `/etc/dhcpcd.conf.wifi` et `/etc/dhcpcd.conf.AC`. Ils seront utilisés pour activer et désactiver le point d'accès.

**Note**: quand le point d'accès est actif, le RaspberryPi n'a plus accès à Internet ou au réseau Wi-Fi.

#### 1.9.2.3 Configurer le dnsmask avec:

```shell
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
```

```shell
sudo nano /etc/dnsmasq.conf
```

Ceci ouvrira un fichier. Descendre au bas du fichier et ajouter :

```vim
interface=wlan0 # Listening interface
dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h
                # Pool of IP addresses served via DHCP
domain=wlan     # Local wireless DNS domain
address=/gw.wlan/192.168.4.1
                # Alias for this router
```

![29](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/29.JPG)

_Figure 29. : Terminal avec le fichier dnsmask.conf modifié_

`Ctrl+s` et puis `Ctrl+x`

```shell
sudo rfkill unblock wlan
```

#### 1.9.2.4 Configurer hostapd

```shell
sudo nano /etc/hostapd/hostapd.conf
```

Ceci ouvrira un fichier. Descendre au bas du fichier et ajouter et modifier comme ci-dessous :

```vim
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
```

Noter la ligne `ssid=PiEncoder`: cela configure le nom du point d'accès.

Noter la ligne `wpa_passphrase=amylior1234`: cela configure le mot de passe du point d'accès.

Noter la ligne `country_code=CA`: cela configure l'ordinateur pour utiliser les fréquences sans fil correctes au Canada. Adapter cette ligne et spécifier le code ISO composé de deux lettes pour votre pays. Voir sur Wikipédia pour une liste des codes ISO 3166-1 à deux lettres.

![30](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/30.JPG)

_Figure 30. : Terminal du fichier hostapd.conf édité_

Vous pouvez maintenant vous connecter via le point d'accès du RapsberryPi comme sur n'importe quel réseau Wi-Fi. (ATTENTION, la connexion Internet n'est pas partagée via le point d'accès).

### 1.9.3 Raccourci sur le bureau

Quand tout est OK, vous pouvez copier sur le bureau les fichiers:

`install_OS/activate_accessPoint.sh`

et

`install_OS/desactivate_accessPoint.sh`

![31](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/31.JPG)

_Figure 31. : le bureau du RaspberryPi avec les raccourcis pour contrôler le point d'accès_

Vous pouvez maintenant redémarrer le système.

Au redémarrage, le Wi-Fi est désactivé et le point d'accès est activé. Vous pouvez voir le point d'accès du RaspberryPi sur les réseaux disponible sur votre ordinateur ou téléphone.

Le Wi-Fi ou le mode point d'accès du RaspberryPi ne peuvent être actifs en même temps. 

Pour activer le Wi-Fi, utiliser le raccourci d'activation. Pour activer le point d'accès, utiliser le raccourci de désactivation.