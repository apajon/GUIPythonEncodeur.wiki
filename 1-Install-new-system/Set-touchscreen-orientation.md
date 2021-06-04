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

Write the following command: 

```shell
sudo nano /boot/config.txt
```

and press `ENTER`.

Scroll down to the end of the file and add: 

    lcd_rotate=2

![14](https://github.com/apajon/GUIPythonEncodeur/blob/40645e08225269486e0f0c7daa0785421ba219ee/_IMAGES%20DOCUMENTATION/14.JPG)

_Figure 14. : modification of /boot/config.txt_

Then press `Ctrl+s` (to save) and then `Ctrl+x` (to quit)

To reboot write:

```shell
sudo reboot
```

and press `ENTER`.