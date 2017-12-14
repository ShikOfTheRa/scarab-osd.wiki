
---
Completed and committed in main repository:-
* OSD    - GPSOSD – Auto re-calibrate home and altitude
* OSD    - GPSOSD – Improved accuracy for home altitude / location setting
* OSD    - GPSOSD – Amended landing criteria. config.h options available
* OSD    - GPSOSD – Improved startup status
* CODE   - Significant memory improvements

---
Completed and committed in developement repository:-
* Wind direction / speed indicator

---
Planned for next release:
* BUG    - GUI horizon toggle may be incorrect
* Descriptive character font for for heading / angle to home
* Autocell selection on GUI
* Improved first connect speed
* Lost model display

---
APM/PX4 development:-

* Airspeed (vs Groundspeed?) Update: Choose one or other in config. Both ready for next release
* Windspeed
* Wind direction
* Waypoint direction
* Distance to current Waypoint
* Climb/Descent rate Update: This is available as a slider icon 
* Review use of baro / gps alt. GPS alt always used

Partially complete:
* Waypoint number (working for iNav etc. Require inclusion for APM
* Efficiency-Glide range (https://github.com/night-ghost/minimosd-extra/blob/master/wiki/Pan_efficiency.md)
* Percent battery used (capacity is set in the FC setup)

Complete:
* Specify TEXT as default for MAVLINK modes 
* Additional Modes supported as below

Plane flight modes completion status-
* CIRCLE
* STABILIZE
* TRAINING
* ACRO
* FBWA
* FBWB
* CRUISE
* AUTOTUNE
* Auto
* RTL
* Loiter
* AVOID_ADSB - Requires adding
* Guided
* QSTABILIZE - Requires adding
* QHOVER - Requires adding
* QLOITER - Requires adding
* QLAND - Requires adding
* Stabilize - duplicate?

Copter flight modes completion status:
* Acro
* AltHold
* Auto
* Guided
* Loiter
* RTL
* Circle
* Land
* Drift
* Sport
* Flip
* AutoTune
* PosHold
* Brake - Requires adding
* Throw - Requires adding
* Avoid_ADSB - Requires adding
* Guided_NoGPS - Requires adding
* QRTL - Requires adding

---
Not yet planned:
* menu access from GPSOSD
* Amend BF/CF support for MSP changes https://github.com/ShikOfTheRa/scarab-osd/pull/410
* Support for displaying PID RPW values for in flight tuning
* Display GPS max instead of BARO max at end of flight summary
* Fast start - Autodetect MAX ready or timeout
* GPS time for UBLOX
* HDOP for UBLOX
* Select RC type in GUI
* Thermal Assistant
* Sonar Altitude 
* Add output pin support - based upon RC data
* Add support for MSP_API_VERSION / display on home page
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
 








