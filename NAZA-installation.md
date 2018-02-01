## Hardware connectivity

[Naza connection diagram](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/DIAGRAMS/MWOSD%20NAZA%20connection.png)

***


## Installing and configuring 
See wiki guides [Custom FW installation guide](/ShikOfTheRa/scarab-osd/wiki/Custom-installation-guide)

***
## NAZA specific configuration - config.h file

### Select NAZA controller type:
* //#define NAZA

### Select the aircraft type:
* //#define ROTORCRAFT
* //#define FIXEDWING

### Optional Considerations:

/********************       NAZA Settings         ************************/

//#define NAZAMODECONTROL           // Enables NAZA mode control display using a PWM signal into OSD RSSI pin.

//#define HIDEARMEDSTATUS           // Enable to hide ARMED / DISARMED status
