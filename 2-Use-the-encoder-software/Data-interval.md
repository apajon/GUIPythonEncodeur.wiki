## 2.6 Data interval

In the Data interval section, in the tab _Options_ you can select the minimal sampling period of counted impulse in milliseconds.

![43](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/43.jpg)

_Figure 43. : Main GUI of the Encoder software with Data Interval section_

**Note**: This value does not influence the data display framerate.

**Note**: The last saved value is used even if it is not the value written at the start of the system.

**Note**: The min-max possible values are blocked. Check in `config.cfg` file in section `[encoder]` the value of `minivaluedataint `and `maxvaluedataint`. They must follow the encoder specifications.

**Note**: The value of the data interval (in milliseconds) is displayed on the status bar (at the bottom).

![44](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/44.JPG)

_Figure 44. : Settings in config.cfg file of the min-max Data interval_