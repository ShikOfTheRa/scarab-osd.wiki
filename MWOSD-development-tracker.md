### Work in progress for next release:

### Reported BUG list:
* FIXED BUG - top line / others not represented accurately. Fixed as far as possible...
* FIXEDBUG - 2.0 dev - Alt below 10m
* FIXED BUG - 2.0 dev - OSD locks after saving settings.
* FIXED BUG - 2.0 dev - mav modes incorrect (bot bug - support for 4.0 new modes
* FIXED BUG - 2.0 dev - Slow serial when VSYNC enabled
* FIXED BUG - 2.0 dev - Summary overwrite done?
* FIXED BUG - 2.0 dev - Menu access done?
* FIXED BUG - 2.0 dev - H MEMORY
* FIXED - Resolve Master conflicts
* BUG - flickering on top line

### Wishlist (Not in any order!):
* CRSF RSSI/LQ in KISS 
* GHOST RSSI/LQ in KISS 
* GUI - add path settings - unable to find request
* Battery % consumed
* Mavlink to use uncalculated alt. Not implementing for now. Possibly later option
* Sentinel Tracker telemetry module


### Completed in development pending release:

* Display option for battery % remaining - mavlink
* Support for new Sentinel antenna tracker
* Display VTX and make GUI element
* Display cell voltage and make GUI element
* Display PID and make GUI element
* ESC Telemetry OSD target 
* Support for full screen layout in PAL
* PAL/NTSC autocam option without PAL position manipulation
* Faster GUI-OSD read / write operations
* Improved serial performance - especially mavlink
* Improved VSYNC performance
* VSYNC - use if detected
* GUI - 1.9 > 2.0 settings import
* Support for APM take off mode (fixed wing)
* GPS - co-ordinates in DDMMSS 
* GUI - copy layouts
* GUI - move within character editor 
* GUI - extend calibration range to 2601 for non std mavlink RSSI
* GUI element ADSB
* BUG - RSSI for CH8 in KISS
* BUG - font upload corruptions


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

