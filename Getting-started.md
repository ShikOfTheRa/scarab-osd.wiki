#Getting started - quick overview guide

Installing MWOSD onto your hardware 
* Connect OSD via USB and install any drivers necessary 
* Download MWOSD software
* Download Arduino IDE
* Open Arduino IDE and configure Arduino Baord/Processor/Com port
* Open arduino IDE and browse to / load MWOSD.INO from MW_OSD folder
* Select config.h tab from within Arduino
* define OSD Hardware by removing "//" from beginning of line for your HARDWARE 
* define Flight Controller by removing "//" from beginning of line for your CONTROLLER 
* define Aircraft Type  by removing "//" from beginning of line for your AIRCRAFT TYPE 
* Click Sketch and Upload from Arduino menu

Configuring MWOSD
* Download MWOSD configurator
* Select correct com port and baud rate
* Default baud is 115200. For APM/PIXHAWK it is 57600
* Connect and amend settings as you require.

 
#Getting started - quick overview guide


firmware is available [here](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/Downloads.md)
MWOSD GUI configurator is available [here](https://chrome.google.com/webstore/detail/mwosd-configurator/jdfbjgomfcfpgkdjfnmekbkhkbgfminf?hl=en)
To install MWOSD firmware on your hardware, you will need Arduino which is available available [here](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous)

Configure Arduino to connect to your board:
* Board = Arduino Pro or Pro Mini
* Processor = Atmega328((5v,16 MHz)
* Port = COMX that matches your USB connection to the OSD hardware
  
Instructions for compiling and installing MWOSD onto hardware are here
