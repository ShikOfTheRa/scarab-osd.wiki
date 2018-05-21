R1.8 bugs:

* Confirmed/fixed - Ardupilot. Wind direction out by 180 - same for other minim firmware available
* Confirmed/fixed - iNav. Baro alt displays 0 when baro used. GPS OK
* Confirmed/fixed - iNav. OSD LOW/MID/HIGH are switched around
* Confirmed/fixed - iNav. Glidescope always shows lowest
* Confirmed/fixed - All. imperial miles handling incorrect
* Cosmetic - iNav. Pitch values incorrect when yaw alignment changed
  - If value changes according to alignment this is an iNav issue. MSP target should not need to know alignment.
  - I believe OSD and iNAV is working as intended. See comments below.
  - Note this can be enabled in config.h using //#define INVERT_PITCH_SIGN
  - Not sure there is any standard for pitch up being positive. I will make pitch up being positive as it seems more popular. From next service pack.

* Unconfirmed - All. RSSI incorrect function outside of limits for PWM values

R1.8+ Pending test

* iNav Airspeed 
* iNav GPS DOP

---
Not yet planned:
* MSP_RTC support
* MSP V2 support
* Turdtle mode support. status ex
* Barometric altitude - Mavlink and KK vario options
* Improved formatting of displayitem right justified. Hide leading spaces. e.g. mavdistance
* Adjustable brightness for characters
* UBLOX Galileo support
* Improved first connect speed
* Lost model display
* Efficiency-Glide range (https://github.com/night-ghost/minimosd-extra/blob/master/wiki/Pan_efficiency.md)
* Percent battery used (capacity is set in the FC setup)
* ALT options - bar / gps / asl /agl
* menu access from GPSOSD
* Amend BF/CF support for MSP changes https://github.com/ShikOfTheRa/scarab-osd/pull/410
* Support for displaying PID RPW values for in flight tuning
* Display GPS max instead of BARO max at end of flight summary
* Fast start - Autodetect MAX ready or timeout
* GPS time for UBLOX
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