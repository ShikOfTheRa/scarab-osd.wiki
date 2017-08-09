 
***

Installing MWOSD onto your hardware - for standard installations
* Download the [Chrome configurator GUI](https://chrome.google.com/webstore/detail/mwosd-configurator/jdfbjgomfcfpgkdjfnmekbkhkbgfminf)
* Connect OSD via USB and install any drivers necessary 
* Select Com port
* Click "Flash" Icon, Select firmware from drop down list and click ""Load online hex firmware"
* Click "Flash FW" button 
* Select correct baud rate
* Default baud is 115200. For APM/PX4/MAVLINK it is 57600
* Click "Connect" icon and amend settings as you require
* OSD will require fonts to be uploaded from GUI 
 
***

Installing MWOSD onto your hardware - for custom installations
* Download [MW OSD software](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/Downloads.md) of your choice.
* Download [Arduino](http://arduino.cc/en/Main/Software) (1.6.5 is build version)
* Download the [Chrome configurator GUI](https://chrome.google.com/webstore/detail/mwosd-configurator/jdfbjgomfcfpgkdjfnmekbkhkbgfminf)
* Connect OSD via USB and install any drivers necessary 
* Open Arduino IDE and configure Arduino Board/Processor/Com port
* From within Arduino IDE, and browse to / load MWOSD.INO from MW_OSD folder
* Select config.h tab from within Arduino
* define OSD Hardware by removing "//" from beginning of line for your HARDWARE 
* define Flight Controller by removing "//" from beginning of line for your CONTROLLER 
* define Aircraft Type  by removing "//" from beginning of line for your AIRCRAFT TYPE 
* Click Sketch and Upload from Arduino menu

Configuring MWOSD
* Select correct com port and baud rate
* Default baud is 115200. For APM/PIXHAWK it is 57600
* Connect and amend settings as you require.
* OSD will require fonts to be uploaded from GUI 
 
***

Software links 
* MOWOSD firmware for custom installs is available [here](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/Downloads.md)
* MWOSD GUI configurator is available [here](https://chrome.google.com/webstore/detail/mwosd-configurator/jdfbjgomfcfpgkdjfnmekbkhkbgfminf?hl=en)
* Arduino IDE is available available [here](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous)
 
***

Arduino IDE should be configured from tools menu as follows:
* Board = Arduino Pro or Pro Mini
* Processor = Atmega328((5v,16 MHz)
* Port = COMX that matches your USB connection to the OSD hardware
  
