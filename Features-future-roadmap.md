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

R1.8+ new features completed

* iNav GPS DOP

R1.8+ Pending test

* iNav Airspeed 
* iNav RTC - display date/time when armed for logging
* iNav RTC - display date/time on any screen layout
* Mavlink component id now an option in config

---
Requests - Not yet planned:
* Digital font
* Display specified screen in RTH/failsafe mode
* Show autothrottle values. Not just raw
* Show cell voltage option - GUI
* iNAV via mavlink telemetry
* Display conditional GPS only Move to GUI - adjustable brightness
* Move to GUI - adjustable brightness
* Move to GUI Sonar Altitude / higher resolution 
* Fresnel warning indicator/glidescope
* Turdtle mode support. status ex
* Lost model display
* Barometric altitude - Mavlink and KK vario options
* Improved first connect speed
* ALT options - bar / gps / asl /agl
* GPS time for UBLOX
* Display GPS max instead of BARO max at end of flight summary
* Sensor input mapping to outputs (Analog/PPM)


* AUTOBAUD discovery
* Improved formatting of display item right justified. Hide leading spaces. e.g. mavdistance
* UBLOX Galileo support
* Efficiency-Glide range (https://github.com/night-ghost/minimosd-extra/blob/master/wiki/Pan_efficiency.md)
* Percent battery used (capacity is set in the FC setup)
* menu access from GPSOSD
* Amend BF/CF support for MSP changes https://github.com/ShikOfTheRa/scarab-osd/pull/410
* Support for displaying PID RPW values for in flight tuning
* Fast start - Autodetect MAX ready or timeout
* Thermal Assistant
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
* Improved heading / pitch& roll graphics 
* Move AHI/crosshair with camera gimbal RC ch
* Use aernotautical units - knots - speed, nautical miles - distance, feet - altitude
* Servo config page for fixedwing
* Platformio migration from "." to "-"
* Code quality - Tidy up float calcs
* Code quality - General review
* Code quality - Memory improvements
 
---