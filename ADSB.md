This allows the display of data and a proximity warning for the nearest ADSB equipped aircraft for safe UAV flights. 
This uses the excellent uAvionix pingRX tiny ADSB receiver that weighs ong 5 grams. It is designed specifically for UAV.

The OSD will show the following on the display
* direction to the aircraft - relative to the UAV pilot's FPV feed
* distance to the aircraft
* relative altitude of the aircraft

[uAvionix pingRX tiny ADSB receiver](https://uavionix.com/products/pingrx/)



## Installing and configuring - ardupilot 

* OSD must be installed using [custom install instructions](https://github.com/ShikOfTheRa/scarab-osd/wiki/Custom-installation-guide) with ADSBAWARE enabled in config.h 
* [Ardupilot instructions for configuring uAvionix pingRX](https://ardupilot.org/copter/docs/common-ads-b-receiver.html)

***

Note This functionality is currently for Ardupilot users only.

See also ADSBSTATION and BUDDYFLIGHT.