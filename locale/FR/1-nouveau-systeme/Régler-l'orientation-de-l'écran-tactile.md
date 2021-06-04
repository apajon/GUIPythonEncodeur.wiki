## 1.6 Régler l'orientation de l'écran tactile

Si l'écran tactile est de haut en bas en conformité avec l'orientation avec le boitier, il y a deux façons de faire tourner l'écran, la facile et la moins facile (respectivement avec et sans un script automatique). 

### 1.6.1 Avec un script

utiliser le script nommé `install_OS/install_rotate_lcd.sh`

Redémarrer le système pour activer la modification et retourner l'écran. 

### 1.6.2 Avec le terminal de commandes

Ouvrir un nouveau terminal avec `Ctrl+shift+T` ou cliquer sur le bouton de la barre de menu.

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

Descendre en bas du fichier et ajouter: 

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