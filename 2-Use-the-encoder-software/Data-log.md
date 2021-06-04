## 2.7 Data log

### 2.7.1 Format file

The data logs are recorded in a text file (.txt) in CSV format.

The first line is the header column of the CSV format and the column delimiter is `,`.

**Note**: don’t forget the space after the comma in the column delimiter.

![45](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/45.JPG)

_Figure 45. : Example of data log file_

The recorded data are:

- 
    TimeRecording: in second, the duration, from the software opening.
- 
    PositionChange: the number of impulses detected by the encoder during the last time interval with a duration represented by TimeChange.
- 
    TimeChange: in milliseconds, the time interval since the last time impulse was counted, related to PositionChange.
- 
    IndexTriggered: I don’t know what it is exactly since I have used it. Check Phidget22 documentation for more information.

### 2.7.2 Filename

You can choose the filename with `File`, in the tab `Options`.

![46](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/46.jpg)

_Figure 46. : Main GUI of the Encoder software to choose filename_

**Note**: The filename is automatically incremented starting with 00 when starting the data recording. The file created with filename `XXXX_` are like: `XXXX_00.txt`, `XXXX_01.txt`, `XXX_02.txt`, …

**Note**: The last saved filename is used even if it is not the filename written at the start of the system.

**Note**: The name of the file in which the data log is saved is written on the status bar (at the bottom).

### 2.7.3 Folder

You can choose the folder path with `Directory`, in the tab `Options`. The folder path is where the data is saved in log files. The folder is automatically created if needed.

![47](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/47.jpg)

_Figure 47. : Main GUI of the Encoder software to choose filename_

**Note**: if you use `./` at the start of the folder name, the folder will be in the same folder of the software.

**Note**: if you only use `./` as a folder name, the data log file will be directly in the folder containing the software.

**Note**: don’t forget to put a `/` at the end of the folder name. if not, the folder name will be used and you will obtain:

- 
    Folder name: `./YYYY`
- 
    File name: `XXXX`
- 
    Resulting filename `YYYYXXXX_00.txt`

**Note**: The last saved folder path is used even if it is not the folder path written at the start of the system.

**Note**: The name of the folder is written on the status bar (at the bottom).

