
---
Completed and committed in main repository:-
* OSD    - GPSOSD – Auto re-calibrate home and altitude whilst waiting launch
* OSD    - GPSOSD – Improved accuracy for home location setting
* OSD    - GPSOSD – Improved accuracy for home altitude setting
* OSD    - GPSOSD – Amended config.h - more options available
* OSD    - GPSOSD – Improved startup status indication
* OSD    - Support for Holybro PDB
* OSD    - MASKGPSLOCATION - display with major digits masked "XXX.DDDDDDD" still find missing aircraft
* BUG    - MAVLINK incorrect distance calculation
* OSD    - added option to disable flight timer (set timer to 0)
* BUG    - flight summary shown briefly in some scenarios. Stays until re-armed (MAVLINK) or 30 secs elapses (GPSOSD)

---
Completed and committed in development repository:-
* Wind direction / speed indicator
* OSD    - PX4/APM – Airspeed 
* OSD    - Wind direction indicator 
* OSD    - PX4/APM - defaults to text mode for MAVLINK modes 
* OSD    - PX4/APM - key MAVLINK modes supported 
* OSD    - PX4/APM - mavlink waypoint step added 
* OSD    - HDOP display for GPSOSD  
* OSD    - can enable / configure autocell detect via GUI  
* OSD    - improved connect from GUI  
* OSD    - autodect BARO/MAG - uses GPS data for fixedwing. Can be enable din config.h
* OSD    - Add support for MSP_API_VERSION / display on home page
* OSD    - Efficiency, average efficiency all available and configurable from GUI
* OSD    - GPA alt and BARO alt available and configurable from GUI
* OSD    - Max speed, Max distance and total distance all available and configurable from GUI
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

---
Planned for next release:
* Improved first connect speed
* Lost model display
---
APM/PX4 development:-

* Windspeed
* Waypoint direction
* Distance to current Waypoint
* Climb/Descent rate Update: This is available as a slider icon 
* Review use of baro / gps alt. GPS alt always used

Partially complete:
* Waypoint number (working for iNav etc. Require inclusion for APM
* Efficiency-Glide range (https://github.com/night-ghost/minimosd-extra/blob/master/wiki/Pan_efficiency.md)
* Percent battery used (capacity is set in the FC setup)

Supported flight modes - fixedwing-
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

Supported flight modes - rotorcraft-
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

---
Not yet planned:
* ALT options - bar / gps / asl /agl
* menu access from GPSOSD
* Amend BF/CF support for MSP changes https://github.com/ShikOfTheRa/scarab-osd/pull/410
* Support for displaying PID RPW values for in flight tuning
* Display GPS max instead of BARO max at end of flight summary
* Fast start - Autodetect MAX ready or timeout
* GPS time for UBLOX
* Select RC type in GUI
* Thermal Assistant
* Sonar Altitude 
* Add output pin support - based upon RC data
* Adjustable ranges for activating layouts
* LTM - add ability to generate GPS heading data.
* FRSY implemenation for receiver side OSD
* I2C master support for direct compass, acc hardware support.
* FRSKY telemetry support 
* Vortex style capacity indicator
* Scaleable pitch - for racers to ensure ahi stays on screen
* Migrate controller/aircraft choice to GUI
* Review throttle autoscaling
* Additional AHI layouts - multiple pitch angles
* Fresnel warning indicator
* pitch / roll angles alarm
* Flight path vector
* Navigation mode layout
* RSSI from CH - GUI
* Implement more descriptive "help" text within confih.h
* Improve icon buttons
* Improved heading / pitch& roll graphics 
* Move AHI/crosshair with camera gimbal RC ch
* Use aernotautical units - knots - speed, nautical miles - distance, feet - altitude
* Servo config page for fixedwing
* Platformio migration from "." to "-"
* Code quality - Tidy up float calcs
* Code quality - General review
* Code quality - Memory improvements
 
---
 








