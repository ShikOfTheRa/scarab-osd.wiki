Enhancement requests completed and available for testing SINCE LAST FULL RELEASE:

***

NOTE: This contains important bugfixes that may impact previous beta test releases  
 
NOTE: Users of test releases are strongly encouraged to update.  

NOTE: This is release for testers / early adopters of changes. It has not undergone extensive testing  


Summary of changes in test releases since last main release:

R1.7.X:
- BUG    - APM/PIXHAWK channel re-ordering
- BUG    - APM/PIXHAWK inconsistent home altitude setting
- BUG    - Amperage not working whaen using Amperage via FC, Vlotage via OSD
- BUG    - Amperage alarm incorrect when using OSD mAh AND have it enabled on FC at same time
- BUG    - GPS OSD can lock up in rare case where it receives an invalid packet of zero length payload

- OSD    - PX4 support
- OSD    - BETAFLIGHT/CLEANFLIGHT voltage meter amendments to support changes
- OSD    - FAILSAFE display for FC supporting it via MSP. Different to RTH
- OSD    - AUTOSUMMARY - only display values which are not zero
- OSD    - DEBUG screen available in OSD menu
- OSD    - Climb rate values can be displayed instead of graphical slider
- OSD    - Climb rate alarm
- OSD    - Audio Vario using FC baro or GPS. Requires circuit connected to RSSI pin
- OSD    - Audio Vario using MS5611 baro I2C. Same as KK VARIO. Requires circuit connected to RSSI pin
- OSD    - AHI manipulation options - invert




