# 2 Utilisation du logiciel de l'encodeur

## 2.1 Ouvrir le logiciel d'enregistrement

Normalement, vous allez avoir un dossier `Encoder_Control` sur votre bureau, ouvrez-le.

![32](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/32.JPG)

_Figure 32. : Le bureau du RaspberryPi avec les raccourcis de contrôle du point d'accès_

Vous avec un exécutable `Encoder_Control_GUI`. Exécutez-le.

![33](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/33.JPG)

_Figure 33. : Dossier Encoder_Control_

Le RaspberryPi va demander comment exécuter ce logiciel. Sélectionner Exécuter (sans le termina).

**Note**: Exécuter va fournir de l'information additionnelle, mais principalement pour déboguer.

![34](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/34.JPG)

_Figure 34. : Le bureau du RaspberryPi avec les raccourcis de contrôle du point d'accès.

Comme le logiciel est un paquet dans un fichier, il peut prendre du temps pour exécuter. Soyez patients!

![35](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/35.JPG)

_Figure 35. : Interface graphique principale du logiciel d'encodeur_

## 2.2 Connexion à l'encodeur

Cliquer sur _Connexion_, dans l'onglet _Connexion_ et un message _Connection succeed_ va apparaître.

_![36](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/36.jpg)_

_Figure 36. : Interface graphique du logiciel de l'encodeur avec une connexion réussie_

Si rien n'apparaît, ou la connexion échoue, essayez:

– 
    Débrancher/rebrancher l'encodeur.
– 
    Revenir à la section du logiciel de l'enncodeur et le réinstaller.
– 
    Contacter le développeur: adrien.pajon@gmail.com.

Si tout va bien, si vous déplacez la roue de l'encodeur, vous allez voir les numéros s'afficher relatifs aux mesures.

Chiquer sur `Déconnecter` va déconnecter l'encodeur.

## 2.3 Mesures affichées

Les mesures affichées, toutes dans l'onglet _Connexion_, en ordre de haut en bas sont:

-
    Le temps d'enregistrement: en secondes, affiche la durée depuis que le logiciel est ouvert.
-    
    La variation de position: Le nombre d'impulsions détectées par l'encodeur durant le dernier intervalle de temps avec une durée représentée par la variation de temps. 
-    
    La variation de temps: en millisecondes, l'intervalle de temps depuis la dernière impulsion de temps a été comptée, relativement au changmeent de position.
-
    Distance: en décimètres, la distance absolue totale mesurée par l'encodeur, en avançant and en reculant. La distance est seulement visuelle et n'est pas enregistrée.

Le taux de rafraîchissement (IPS) de l'affichage est de 10 Hz, même si la fréquence d'échantillonage des mesures est supérieure, car un rafraichissement plus rapide est trop vite pour être observable par l'oeil humain. 

![37](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/37.jpg)

_Figure 37. : Interface graphique du logiciel de l'encodeur avec des mesure de l'encodeur_

## 2.4 Enregistrer les données

Cocher sur la case _Enregistrement_, dans l'onglet _Connexion_, commence l'enregistrement des données dans un fichier journal.

![38](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/38.jpg)

_Figure 38. : Interface graphique avec la case enregistrement_

Une boite de message va s'ouvrir pour indiquer que la session d'enregistrement a commencé.

![39](https://github.com/apajon/GUIPythonEncodeur/blob/63555a6eb147f0d98f9cfbcde0f7cf748c96ecbe/_IMAGES%20DOCUMENTATION/39.jpg)

_Figure 39. : Interface graphique avec la boite de message qui indique que la session d'enregistrement a commencé_

Quand les mesures sont enregistrées, la case est cochée et le glisseur est vers la droite (le glisseur est seulement visuel).

![40](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/40.jpg)

_Figure 40. : Interface graphique quand les mesures sont enregistrées_

Décocher sur la casse enregistrement va arrêter l'enregistrement des mesures dans le fichier journal d'enregistrement et une boite de message va s'ouvrir pour indiquer que la session d'enregistrement s'est terminée.

![41](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/41.jpg)

_Figure 41. : Interface graphique avec la boite de message qui indique que la session d'enregistrement s'est terminée_

## 2.5 Reset distance

The Reset distance button, in the tab _Connexion_, reset the displayed Distance to 0.

**Note**: the displayed Distance is only visual and not recorded in the data log file.

![42](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/42.jpg)

_Figure 42. : Main GUI of the Encoder software to reset Distance measures_

## 2.6 Data interval

In the Data interval section, in the tab _Options_ you can select the minimal sampling period of counted impulse in milliseconds.

![43](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/43.jpg)

_Figure 43. : Main GUI of the Encoder software with Data Interval section_

**Note**: This value does not influence the data display framerate.

**Note**: The last saved value is used even if it is not the value written at the start of the system.

**Note**: The min-max possible values are blocked. Check in `config.cfg` file in section `[encoder]` the value of `minivaluedataint `and `maxvaluedataint`. They must follow the encoder specifications.

![44](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/44.JPG)

_Figure 44. : Settings in config.cfg file of the min-max Data interval_

## 2.7 Data log

### 2.7.1 Format file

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

### 2.7.2 Filename

You can choose the filename with _File_, in the tab _Options_.

![46](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/46.jpg)

_Figure 46. : Main GUI of the Encoder software to choose filename_

**Note**: The filename is automatically incremented starting with 00 when starting the data recording. The file created with filename “XXXX_” are like: XXXX_00.txt, XXXX_01.txt, XXX_02.txt, …

**Note**: The last saved filename is used even if it is not the filename written at the start of the system.

### 2.7.3 Folder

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

## 2.8 Quick plot

Clicking on the button _Graph_, in the tab _Graph_ will display the plot from the last data log file.

![48](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/48.jpg)

_Figure 48. : Main GUI of the Encoder software to choose filename_

A graph will appear in the space dedicated to it, and plot based on the last data log file with:

– 
    The name of the data log file used for the plot is readable in the title of the graph.
– 
    The absciss represents the timeline of the recorded data in s.
– 
    The recorded velocity (blue) in m/s is plotted with its scale on the left side.
– 
    The recorded position (red) in m is plotted with its scale on the right side.

![49](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/49.JPG)

_Figure 49. : Example of data log plotting_

**Note**: The data log file used to plot the data is based on the last saved folder path + filename.

**Note**: The plot search for the last of consecutive data log files. Which means that if you have (for example) files from 00 to 05 but the 04 is missing, the 03 will be plotted.

**Note**: You need to close the plot window before accessing the main GUI.

## 2.9 Language

You can choose the language you want the text in the software to be displayed. To do that, select in the menu bar _Display_, then _Language_, and you can choose between English (ENG) and French (FR).

![50](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/50.jpg)

_Figure 50. : How to change the language_

Note: When you chose the application, the language setting is saved when you re-open it.

## 2.10 Color settings

We have designed this application to be customizable. The user can personalize it to be like he wants.

### 2.10.1 Clear mode

The clear mode is mostly made of white and light tones, and the text is black. To choose it, select in the menu bar _Display_, then _Color_, then _Clear mode_ (`CTRL `+ `C`).

![51](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/51.jpg)

_Figure 51. : How to change the colors to the clear mode_

![52](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/52.jpg)

_Figure 52. : The clear mode_

### 2.10.2 Dark mode

The clear mode is mostly made of darkened grey tones, and the text is black. To choose it, select in the menu bar _Display_, then _Color_, then _Dark mode_ (`CTRL `+ `S`).

![53](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/53.jpg)

_Figure 53. : How to change the colors to the dark mode_

![54](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/54.jpg)

_Figure 54. : The dark mode_

### 2.10.3 Personnalisable background color

To choose the background color, select in the menu bar _Display_, then _Color_, then _Choose a background color_ (`CTRL `+ `P`). A new tab with a color dialog will appear, in which you can choose the color you want for the background.

![55](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/55.jpg)

_Figure 55. : How to choose custom a background color_

![56](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/56.jpg)

_Figure 56. : The Color dialog_

![57](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/57.jpg)

_Figure 57. : An example of custom background color_

### 2.10.4 Personnalisable text color

To choose the text color, select in the menu bar _Display_, then _Color_, then _Choose a text Color_ (`CTRL `+ `Q`). A new tab with a color dialog will appear, in which you can choose the color you want for the text.

![58](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/58.jpg)

_Figure 58. : How to choose custom a text color_

![59](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/59.jpg)

_Figure 59. : The color dialog_

![60](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/60.jpg)

_Figure 60. : An example of a custom text color_

## 2.11 Font setting

### 2.11.1 Font

To choose the font of the text, select in the menu bar _Display_, then _Modify font_, then _Font_ (`CTRL `+ `M`). A new tab with a font dialog will appear, in which you can choose different parameters for the text like the font, its size and some styling.

![61](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/61.jpg)

_Figure 61. : How to choose a custom font_

![62](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/62.jpg)

_Figure 62. : The Font dialog_

![63](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/63.jpg)

_Figure 63. : An example of a custom font_

### 2.11.2 Default font

To reset the font parameters of the text to the default ones, select in the menu bar _Display_, then _Modify font_, then _Default font_ (`CTRL `+ `D`). These default parameters are the _MS Shell Dlg 2_ font at the size 8.

![64](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/64.jpg)

_Figure 64. : How to reset the font to the default one_

![65](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/65.jpg)

_Figure 65. : The default font_

## 2.12 Help Menu

### 2.12.1 About
If the user wants to see who participated in the development of this application, he can select in the menu bar _Help_, then _About_. It will open the about tab, where there is some information. To do the same thing, he can only click on the about tab.

![66](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/66.jpg)

_Figure 66. : How to access the section about_

![67](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/67.jpg)

_Figure 67. : The section about_

### 2.12.2 Help online
If the user wants to learn more about the application, he can select in the menu bar _Help_, then _Help online_. It will open an Internet page on the Git repo of this application: [https://github.com/apajon/GUIPythonEncodeur/](https://github.com/apajon/GUIPythonEncodeur/).

![68](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/68.jpg)

_Figure 68. : How to access to the Git repo_

### 2.12.3 Wiki
If the user wants to access this wiki directly from the software, he can select in the menu bar _Help_, then _Wiki_. It will open a web tab directly to the root of this Wiki.

![69](https://github.com/apajon/GUIPythonEncodeur/blob/2c2de622c0be1493206547f4f04b08287ca42d12/_IMAGES%20DOCUMENTATION/69.jpg)

_Figure 69. : How to access to the Wiki_