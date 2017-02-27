##Hardware connectivity

[Naza connection diagram](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/MWOSD%20NAZA%20connection.png)


##Installing and configuring 
See wiki guides general installation instructions


## NAZA specific configuration - config.h file

### Select the GPS chip type by removing the comments:
* //#define NAZA

### Select the aircraft type:
* //#define ROTORCRAFT
* //#define FIXEDWING

### Optional Considerations:

/********************       NAZA Settings         ************************/

//#define NAZAMODECONTROL           // Enables NAZA mode control display using a PWM signal into OSD RSSI pin.

//#define HIDEARMEDSTATUS           // Enable to hide ARMED / DISARMED status
