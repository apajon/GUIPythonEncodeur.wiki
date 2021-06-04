## 1.8 Install Mosquitto (optional but recommended)

Mosquitto is useful to facilitate the recording of Encoder data with a high sampling frequency.

Two ways to install, the easy one and less easy (respectively with and without automatic script).

### 1.8.1 With script

Use the script named `install_OS/installMosquitto.sh`

Reboot the system is not required.

### 1.8.2 With command line

Open a new terminal with `Ctrl+shift+T` or click on the menu bar button

![19](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/19.JPG)

_Figure 19. : Button to open a new terminal_

Use the command:

```Shell
sudo apt update
```

```Shell
sudo apt install -y mosquitto mosquitto-clients
```

![20](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/20.JPG)

_Figure 20. : Terminal with install command_

Activate the service with: 

```Shell
sudo systemctl enable mosquitto.service
```

![21](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/21.JPG)

_Figure 21. : Terminal with activation service command_

Verify that Mosquitto is well installed and running with: 

```Shell
mosquitto -v
```

![22](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/22.JPG)

_Figure 22. : Terminal with verification command of Mosquitto_

**Note**: sometimes the command `mosquitto -v` prompts a warning message saying `Error: Address already in use`. That warning message means that your Mosquitto Broker is already running, so don’t worry about that.