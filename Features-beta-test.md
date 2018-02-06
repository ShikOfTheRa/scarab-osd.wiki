Enhancement requests completed and available for testing SINCE LAST FULL RELEASE:

***

NOTE: This contains important bugfixes that may impact previous beta test releases  
 
NOTE: Users of test releases are strongly encouraged to update.  

NOTE: This is release for testers / early adopters of changes. It has not undergone extensive testing  


Summary of changes in test releases since last main / patch release:

---
R1.8.0:

* OSD    - PX4/APM – Airspeed 
* OSD    - PX4/APM – Wind direction indicator 
* OSD    - PX4/APM - All major MAVLINK modes supported 
* OSD    - PX4/APM - waypoint step displayed when in WAYP mode 
* OSD    - PX4/APM - distance to waypoint displayed when in WAYP mode 
* OSD    - PX4/APM - temperature 
* OSD    - PX4/APM - HDOP display
* OSD    - PX4/APM - vertical speed
* OSD    - PX4/APM - support for up to 16 channels
* OSD    - PX4/APM - support for bat2 voltage from FC
* OSD    - PX4/APM - support for different MAVSYSID configurable from GUI
* OSD    - GPSOSD - RC TX config + PWM/PPM select for AEROMAX OSD hardware
* OSD    - GPSOSD - HDOP display option
* OSD    - GPSOSD – Auto re-calibrate home and altitude whilst waiting launch
* OSD    - GPSOSD – Improved accuracy for home location setting
* OSD    - GPSOSD – Improved accuracy for home altitude setting
* OSD    - GPSOSD – Amended config.h - more options available
* OSD    - GPSOSD – Improved startup status indication
* OSD    - xFLIGHT – Wind direction indicator  
* OSD    - xFLIGHT – FC version displayed on home page
* OSD    - Configurable from GUI - automatic battery cell count and alarms  
* OSD    - Configurable from GUI - GPS alt and BARO alt
* OSD    - Configurable from GUI - efficiency and average efficiency
* OSD    - Configurable from GUI - max speed, max distance and total distance
* OSD    - Configurable from GUI - display with major digits masked "XXX.DDDDDDD" still find missing aircraft
* OSD    - Configurable from GUI - disable alarms (set to 0)
* OSD    - Configurable from GUI - RSSI from RX channel
* OSD    - Configurable from GUI - Audio Vario deadband and throttle cut
* OSD    - Configurable from GUI - Vario bar size for increased resolution
* OSD    - OSD support for Holybro PDB
* OSD    - OSD support for ImpulseRC hardware
* OSD    - Significantly improved AUTO DETECT for NTSC/PAL. Live autoswitching
* OSD    - AEROMAX hardware - support for full KK barometric audiovario
* OSD    - MASKGPSLOCATION - display with major digits masked "XXX.DDDDDDD" still find missing aircraft
* OSD    - added option to disable flight timer (set timer to 0)
* BUG    - MAVLINK incorrect distance calculation
* BUG    - flight summary shown briefly in some scenarios. Stays until re-armed (MAVLINK) or 30 secs elapses (GPSOSD)
* FONT   - Updated home arrow
* FONT   - new direction / wind indicator arrow
* FONT   - added home angle indicator icon
* FONT   - added heading angle indicator icon
* FONT   - added air speed indicator icon
* FONT   - added ground speed indicator icon
* FONT   - added max speed/alt/distance indicator icon
* FONT   - updated efficiency indicator icon
* FONT   - updated throttle indicator icon
* FONT   - pitch / roll indicator icons
* FONT   - added HDOP indicator icons
* GUI    - full rework of system internals
* GUI    - significantly more configurable items
* GUI    - reads settings from OSD - accurate preview represenation
* GUI    - more accurate preview represenation of actual OSD screen
* GUI    - support for programming via passthough
* GUI    - drag/drop elements on screen 
* GUI    - enable/disable elements by switch 
* GUI    - centre mouse click to select switch from screen element 
* GUI    - MSP emulator changes to support iNAV 


Supported APM / PX4 flight modes - fixedwing:
* CIRCLE        - YES
* STABILIZE     - YES
* TRAINING      - YES
* ACRO          - YES
* FBWA          - YES
* FBWB          - YES
* CRUISE        - YES
* AUTOTUNE      - YES
* Auto          - YES
* RTL           - YES
* Loiter        - YES
* AVOID_ADSB    - NO
* Guided        - YES
* QSTABILIZE    - NO
* QHOVER        - NO
* QLOITER       - NO
* QLAND         - NO
* STABIKIZE2    - NO

Supported APM / PX4 flight modes - rotorcraft:
* Acro          - YES
* AltHold       - YES
* Auto          - YES
* Guided        - YES
* Loiter        - YES
* RTL           - YES
* Circle        - YES
* Land          - YES
* Drift         - YES
* Sport         - YES
* Flip          - YES
* AutoTune      - YES
* PosHold       - YES
* Brake         - NO
* Throw         - NO
* Avoid_ADSB    - NO
* Guided_No GPS - NO
* QRTL          - NO
