### Work in progress for next release:

### Reported BUG list / WIP:
* FIXED BUG - top line / others not represented accurately. Fixed as far as possible...
* FIXED BUG - Alt below 10m
* FIXED BUG - 2.0 dev - OSD locks after saving settings.
* FIXED BUG - 2.0 dev - mav modes incorrect (bot bug - support for 4.0 new modes
* FIXED BUG - 2.0 dev - Slow serial when VSYNC enabled
* FIXED BUG - 2.0 dev - Summary overwrite done?
* FIXED BUG - 2.0 dev - Menu access done?
* FIXED BUG - 2.0 dev - H MEMORY
* FIXED BUG - 2.0 dev - flickering on top line
* FIXED CHANGE - 2.0 dev - ALT crosshair
* FIXED CHANGE - 2.0 dev - Unable to move HUD in GUI for new PAL mode
MAXIMUS testing



### Wishlist (Not in any order!):
* CRSF RSSI/LQ in KISS 
* GHOST RSSI/LQ in KISS 
* Sentinel Tracker telemetry module

### Completed in development pending 2.0 release:
* OSD - Antenna tracking support - Sentinel AAT support
* OSD - Display element for battery % remaining
* OSD - Display element for embedded VTX
* OSD - Display element for average cell voltage
* OSD - Display element for PID
* OSD - ESC Telemetry OSD target 
* OSD - Support for full screen layout in PAL
* OSD - PAL/NTSC autocam option without PAL position manipulation
* OSD - Improved serial performance - especially mavlink
* OSD - Improved VSYNC performance
* OSD - VSYNC - automatically use if supporting hardware detected
* OSD - Support for APM take off mode. TKOF (fixed wing)
* OSD - co-ordinates in DDMMSS (config.h option)
* OSD - Support for Mavlink alternative altitude source (config.h option)
* GUI - support for all OSD changes 
* GUI - 1.9 > 2.0 settings import
* GUI - Faster and more reliable GUI-OSD read / write operations
* GUI - copy layouts
* GUI - move within character editor 
* GUI - extend calibration range to 2601 for non std mavlink RSSI
* BUGFIX - RSSI for CH8 in KISS
* BUGFIX - font upload corruptions
* BUGFIX - reduced serial data corruption
* BUGFIX - Correct Alt display in high resolution mode (default < 10m)
* BUGFIX - flickering on top line when using VSYNC

### Completed and released:
https://github.com/ShikOfTheRa/scarab-osd/wiki/Features

---
### Requests - Not yet planned:
* Update canvas mode
* Display PWM value of specified channel
* Make headtracker indicator available
* Flight time remaining
* I2C comapss / acc
* 8s support
* GUI PAL/NTSC preview accuracy
* Glidescope options - scope/angle/display on angle
* Lead/trail icon MASK
* Antenna tracker
* Selectable crosshair fonts
* Display specified screen in RTH/failsafe mode
* Show autothrottle values. Not just raw
* Show cell voltage option - GUI
* iNAV via mavlink telemetry
* Display conditional GPS info only 
* Fresnel warning indicator/glidescope
* Turdtle / cock mode support. status ex
* Lost model display
* Barometric altitude - Mavlink and KK vario options
* Improved first connect speed
* ALT options - bar / gps / asl /agl
* Display GPS max instead of BARO max at end of flight summary
* Sensor input mapping to outputs (Analog/PPM)
* AUTOBAUD discovery
* Improved formatting of display item right justified. Hide leading spaces. e.g. mavdistance
* UBLOX Galileo support
* Efficiency-Glide range (https://github.com/night-ghost/minimosd-extra/blob/master/wiki/Pan_efficiency.md)
* Percent battery used (capacity is set in the FC setup)
* Support for displaying PID RPW values for in flight tuning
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
 
---

