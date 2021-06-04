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

```shell
sudo apt update
```

```shell
sudo apt install -y mosquitto mosquitto-clients
```

![20](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/20.JPG)

_Figure 20. : Un terminal avec la commande d'installation_

Activer le service avec: 

```shell
sudo systemctl enable mosquitto.service
```

![21](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/21.JPG)

_Figure 21. : Un terminal avec la commande pour activer le service_

Vérifier que Mosquitto est bien installé avec la commande: 

```shell
mosquitto -v
```

![22](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/22.JPG)

_Figure 22. : Un terminal avec la commande de vérification de Mosquitto_

**Note**: parfois la commande `mosquitto -v` génère un message d'avertissement disant: `Error: Address already in use.` Ce message signifie que Mosquitto est en train de fonctionner, donc ne pas s'inquiéter par rapport à ça.