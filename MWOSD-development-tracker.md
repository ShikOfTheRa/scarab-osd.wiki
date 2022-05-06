### Work in progress for next release:

### Reported BUG list / WIP:
* FIXED BUG - top line / others not represented accurately. Fixed as far as possible...
* FIXED BUG - Alt below 10m
* FIXED BUG - MAVLINK display corruption on sats lost
* FIXED BUG - 2.0 dev - OSD locks after saving settings.
* FIXED BUG - 2.0 dev - mav modes incorrect (bot bug - support for 4.0 new modes
* FIXED BUG - 2.0 dev - Slow serial when VSYNC enabled
* FIXED BUG - 2.0 dev - Summary overwrite done?
* FIXED BUG - 2.0 dev - Menu access done?
* FIXED BUG - 2.0 dev - H MEMORY
* FIXED BUG - 2.0 dev - flickering on top line
* FIXED CHANGE - 2.0 dev - ALT crosshair
* FIXED CHANGE - 2.0 dev - Unable to move HUD in GUI for new PAL mode
* FIXED CHANGE - 2.0 dev - Bat % default
* GUI - sats missing
* BUILD - Migrate travis CI build system

### Wishlist (Not in any order!):
* Improve speed accuracy (RocketMouse)
* Issues tracker
* Distance remaining
* Different battery capacities
* Large battery capacity - 12s 64Ah
* Canvas mode not working? Test in VSYNC / non VSYNC modes
* COMPLETED RSSI 50Hz - N fault found.
* FIXED LTM2ADSB altitude
* COMPLETED Video Modem - close home set value for testing
* Selectable efficiency option via config.h
* Selectable speed alarm option in config.h

### Completed in development pending release:
https://github.com/ShikOfTheRa/scarab-osd/wiki/Features

### Completed and released:
https://github.com/ShikOfTheRa/scarab-osd/wiki/Features

---
### Requests - Not yet planned:
* Update canvas mode
* Distance remaining
* Display PWM value of specified channel
* Make headtracker indicator available
* Flight time remaining
* I2C comapss / acc
* Glidescope options - scope/angle/display on angle
* Lead/trail icon MASK
* Selectable crosshair fonts
* Display specified screen in RTH/failsafe mode
* Show autothrottle values. Not just raw
* iNAV via mavlink telemetry
* Display conditional GPS info only 
* Fresnel warning indicator/glidescope
* Turdtle / cock mode support. status ex
* Lost model display
* Display GPS max instead of BARO max at end of flight summary
* Sensor input mapping to outputs (Analog/PPM)
* Improved formatting of display item right justified. Hide leading spaces. e.g. mavdistance
* UBLOX Galileo support
* Efficiency-Glide range (https://github.com/night-ghost/minimosd-extra/blob/master/wiki/Pan_efficiency.md)
* Percent battery used (capacity is set in the FC setup)
* Fast start - Autodetect MAX ready or timeout
* Thermal Assistant
* Add output pin support - based upon RC data
* Adjustable ranges for activating layouts
* LTM - add ability to generate GPS heading data.
* FRSKY implementation for receiver side OSD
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
* Use aeronautical units - knots - speed, nautical miles - distance, feet - altitude
* Servo config page for fixedwing
* Platformio migration from "." to "-"
* Code quality - Tidy up float calcs
* Code quality - General review
* Code quality - Memory improvements
* Code quality - formatting 
---

