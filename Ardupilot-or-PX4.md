***
## Ardupilot / PX4 - what is the difference for MWOSD?

MWOSD supports a variety of flight controllers using the MAVLINK protocol

It is important to select the correct one to ensure correct operation. This will be mostly noticeable in the reporting of the active flight mode on the OSD.

There are currently two supported Flight Controller firmware supported:
* Ardupilot
* PX4 

***
Seems simple right? Unfortunately there is some confusion between the two. Here are some of the reasons as to why:
* Ardupilot was ported as an application to run on the PX4 operating system
* Hardware was released as part of the “PX4” packaged called PX4FMU and PX4IO
* Ardupilot or PX4 firmware could both run on the PX4 hardware
* Pixhawk was the evolution of the original PX4 hardware. Associated with PX4, but could run ardupilot 

***
Hardware:
* [Hardware supported by PX4](https://docs.px4.io/en/flight_controller/)
* [Hardware supported by Ardupilot](http://ardupilot.org/plane/docs/common-autopilots.html)

***
Configuration software
* QGroundcontrol is largely associated with PX4
* Mission Planner is largely associated with Ardupilot
* [Configaration software list](http://ardupilot.org/plane/docs/common-choosing-a-ground-station.html#common-choosing-a-ground-station)

***
Summary:
* All that really matters is choosing the correct MWOSD firmware variant (ardupilot or PX4). 
* If you see incorrect modes displayed or mode shows as PX4 or APM, then there is a high probability you have the incorrect firmware.
* If not sure – if you use Qgroundcontrol select PX4 otherwise select Ardupilot 
