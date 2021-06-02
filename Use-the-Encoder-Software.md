- [2 Use the Encoder Software](#2-use-the-encoder-software)
  * [2.1 Start the recording software](#21-start-the-recording-software)
  * [2.2 Connection to the encoder](#22-connection-to-the-encoder)
  * [2.3 Displayed measures](#23-displayed-measures)
  * [The displayed measures, all in the tab _Connexion_, in order from top to bottom are:](#the-displayed-measures--all-in-the-tab--connexion---in-order-from-top-to-bottom-are-)
  * [2.4 Record data](#24-record-data)
  * [2.5 Reset distance](#25-reset-distance)
  * [2.6 Data interval](#26-data-interval)
  * [2.7 Data log](#27-data-log)
    + [2.7.1 Format file](#271-format-file)
    + [2.7.2 Filename](#272-filename)
    + [2.7.3 Folder](#273-folder)
  * [2.8 Quick plot](#28-quick-plot)
  * [2.9 Language](#29-language)
  * [2.10 Color settings](#210-color-settings)
    + [2.10.1 Clear mode](#2101-clear-mode)
    + [2.10.2 Dark mode](#2102-dark-mode)
    + [2.10.3 Personnalisable background color](#2103-personnalisable-background-color)
    + [2.10.4 Personnalisable text color](#2104-personnalisable-text-color)
  * [2.11 Font setting](#211-font-setting)
    + [2.11.1 Font](#2111-font)
    + [2.11.2 Default font](#2112-default-font)
  * [2.12 Help Menu](#212-help-menu)
    + [2.12.1 About](#2121-about)
    + [2.12.2 Help online](#2122-help-online)
    + [2.12.3 Wiki](#2123-wiki)


<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# 2 Use the Encoder Software

## 2.1 Start the recording software

Normally you have an `Encoder_Control` folder on the desktop, open it.

![32](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/32.JPG)

_Figure 32. : RaspberryPi desktop with access point control shortcuts_

You have an `Encoder_Control_GUI` executable. Execute it.

![33](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/33.JPG)

_Figure 33. : Encoder_Control folder_

The RaspberryPi will ask how to execute the software. Select Execute (without terminal).

**Note**: Execute with terminal can give additional information but is mainly for debug.

![34](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/34.JPG)

_Figure 34. : RaspberryPi desktop with access point control shortcuts_

As the software is a bundle in one file, it may take time to execute. Be patient!

![35](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/35.JPG)

_Figure 35. : Main GUI of the Encoder software_

## 2.2 Connection to the encoder

Click on _Connect_, in the tab _Connexion_ and a message _Connection succeed_ will appear.

_![36](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/36.jpg)_

_Figure 36. : Main GUI of the Encoder software with succeeded connection_

If nothing appears or a failed connection, try:

– Unplug/plug the encoder.

– Go back to section the section Encoder software and install again.

– Contact the developer: adrien.pajon@gmail.com.

If everything goes well, if you move the encoder wheel, you will see the displaying numbers related to measures.

Click on `Disconnect` will disconnect the Encoder.

## 2.3 Displayed measures

The displayed measures, all in the tab _Connexion_, in order from top to bottom are:
-
    Time recording: in second, display the duration from the software opening
-    
    Position Change: the number of impulses detected by the encoder during the last time interval with a duration represented by Time Change.
-    
    Time Change: in milliseconds, the time interval since the last time impulse where counted, related to Position Change
-
    Distance: in decimeters, the total absolute recorded distance measured by the encoder, forward and backward. Distance is only visual and is not recorded.

The frame rate (FPS) of display is 10 Hz, even if the measure sampling frequency is higher, because higher FPS is too quick to be observable by humans.

![37](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/37.jpg)

_Figure 37. : Main GUI of the Encoder software with measures from the Encoder_

## 2.4 Record data

Clicking on the _Register_ checkbox, in the tab _Connexion_, starts the recording of measures in a data log file.

![38](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/38.jpg)

_Figure 38. : Main GUI with Register checkbox_

A message box will alert that the recording session has begun.

![39](https://github.com/apajon/GUIPythonEncodeur/blob/63555a6eb147f0d98f9cfbcde0f7cf748c96ecbe/_IMAGES%20DOCUMENTATION/39.jpg)

_Figure 39. : Main GUI with alert of recording session started_

When the measures are recorded, the checkbox is checked and the slider is on the right place (the slider is only visual)

![40](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/40.jpg)

_Figure 40. : Main GUI when measured are recorded_

Clicking on the Register checkbox will stop the recording of measures in the data log file and a message box will alert that the recording session has stopped.

![41](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/41.jpg)

_Figure 41. : Main GUI with alert of recording session stopped_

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