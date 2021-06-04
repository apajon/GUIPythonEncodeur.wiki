## 2.8 Quick plot

Clicking on the button `Graph`, in the tab `Graph` will display the plot from the last data log file.

![48](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/48.jpg)

_Figure 48. : Main GUI of the Encoder software to choose filename_

A graph will appear in the space dedicated to it, and plot based on the last data log file with:

- 
    The name of the data log file used for the plot is readable in the title of the graph.
- 
    The absciss represents the timeline of the recorded data in s.
- 
    The recorded velocity (blue) in m/s is plotted with its scale on the left side.
- 
    The recorded position (red) in m is plotted with its scale on the right side.

![49](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/49.JPG)

_Figure 49. : Example of data log plotting_

**Note**: The data log file used to plot the data is based on the last saved folder path + filename.

**Note**: The plot search for the last of consecutive data log files. Which means that if you have (for example) files from 00 to 05 but the 04 is missing, the 03 will be plotted.
