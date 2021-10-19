## 1.6 Régler l'orientation de l'écran tactile

Si l'image de l'écran tactile est inversée par rapport à l'orientation du boîtier, il y a deux façons d'inverser l'écran, avec un script automatique ou bien avec le terminal de commandes.

### 1.6.1 Avec un script

utiliser le script nommé `install_OS/install_rotate_lcd.sh`

Redémarrer le système pour activer la modification et inverser l'écran. 

### 1.6.2 Avec le terminal de commandes

Ouvrir un nouveau terminal avec `Ctrl+shift+T` ou cliquer sur le bouton dans la barre de menu.

![12](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/12.JPG)

_Figure 12. : Bouton pour ouvrir un nouveau terminal_

Un terminal s'ouvre.

![13](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/13.JPG)

_Figure 13. : Nouveau terminal_

Écrire la commande suivante: 

```shell
sudo nano /boot/config.txt
```

 et appuyer sur `ENTER`.

Descendre au bas du fichier et ajouter: 

```shell
lcd_rotate=2
```

![14](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/14.JPG)

_Figure 14. : modification de /boot/config.txt_

Puis appuyer `Ctrl+s` (pour sauvegarder) et puis `Ctrl+x` (pour quitter)

Pour redémarrer, écrire: 

```shell
sudo reboot
```

et appuyer sur `ENTER`.