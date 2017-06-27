Enhancement requests completed and available for testing SINCE LAST FULL RELEASE:

***

An Audio Vario can be added to the OSD by connecting a simple circuit to one of the pins and coupling it up to one of the pins such as RSSI. Any unused digital output pin can be used. This can then be connected directly to the VTX audio input. The capacitor may not be required dependent upon the input of the VTX.

As this is rarely used functionality, to add this will require editing of config.h and uploading to the OSD using Arduino
Review Audio Vario / climbrate Settings section in config.h for enabling and user configurable settings
  
//#define AUDIOVARIO A3                // Enable this for audio vario on RSSI pin A3

![MWOSD audio vario circuit](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/DIAGRAMS/MWOSD%20audio%20vario%20circuit.PNG)






