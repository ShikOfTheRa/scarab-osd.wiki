### FREE version of MWOSD 

* This early version of the MWOSD GUI and firmware is free and available to all at no charge.
* Please consider the very small cost to run the latest version. It contains many bugfixes and enhancements. 
* The small cost of the GUI helps fund continued and future development
* GPSOSD and Ardupilot / PX4 users should consider only running 1.8 and greater.
* DUE TO ITS AGE, SERIOUSLY CONSIDER UPGRADING TO LATEST VERSION 

### Installing MWOSD 1.6 onto your hardware - for custom installations
* Download [MW OSD 1.6 source code software zip](https://drive.google.com/uc?export=download&id=0B2MInRUrbpWxdFdWVmRsSFJQdVE).
* Download [Arduino](http://arduino.cc/en/Main/Software) (1.6.5 is build version)
* Connect OSD via USB and install any drivers necessary 
* Open Arduino IDE and configure Arduino Board/Processor/Com port
* From within Arduino IDE, and browse to / load MWOSD.INO from MW_OSD folder
* Select config.h tab from within Arduino
* define OSD Hardware by removing "//" from beginning of line for your HARDWARE 
* define Flight Controller by removing "//" from beginning of line for your CONTROLLER 
* define Aircraft Type  by removing "//" from beginning of line for your AIRCRAFT TYPE 
* Click Sketch and Upload from Arduino menu

### Installing MWOSD 1.6 FREE GUI configurator into Google Chrome
The free version is available in the MWOSD 1.6 download pack.
* Click on the three lines shown on the top-right corner in your browser, which will open a menu for you. 
* Click on “Settings.” You will be redirected to your browser’s settings page.
* Once on the Settings page, click on the “Extensions” link given in the left-hand side of your screen. 
* It will take you to the extensions page that shows all the extensions you have installed in your browser.
* On the extensions page, you should see a checkbox on the top saying “Developer mode.” Click on it.
* Drag the MWOSD GUI R1.6.CRX file and drop it onto the extensions page.
* Once you have dropped the file, you may be prompted to add the extension to your browser. 
* Click on “Add” / "Continue" to manually install the extension. 
* Follow the prompts to install it

### Configuring MWOSD
* Select correct com port and baud rate
* Default baud is 115200. For APM/PX4/MAVLINK it is 57600
* Connect and amend settings as you require.
* OSD will require fonts to be uploaded from GUI 
 
### Arduino configuration 
* Arduino IDE should be configured from tools menu as follows:
* Board = Arduino Pro or Pro Mini
* Processor = Atmega328((5v,16 MHz)
* Port = COMX that matches your USB connection to the OSD hardware

### PLEASE CONSIDER UPGRADING TO ACCESS ALL THE IMPROVEMENTS BELOW:

Key Improvements for `R1.9`:-

* OSD    - GUI supported display flight modes as icons or text. Excludes Ardupilot/ PX4 at present (text only) 
* OSD    - GPSTIME support – GUI supported display at arming for flight records.  Alternatively display always or never. 
* OSD    - GPSTIME support – Ardupilot/PX4/iNAV/Betaflight 
* OSD    - Ardupilot/PX4 – GUI supported different tx channel ordering and reversing for menu access
* OSD    - Ardupilot/PX4 – very intermittent home altitude bugfix
* OSD    - Ardupilot/PX4 – mavlink throttle value used instead of RC channel by default
* OSD    - Ardupilot/PX4 – configurable FC alarms level display. Display only alarms levels required 
* OSD    - MSPV2 – support for updated iNAv protocol
* OSD    - iNAV – support for displaying airspeed from FC
* OSD    - Support for GUI configurable higher resolution altitude display e.g. up to 100 meters display x.x m
* OSD    - Support for Dual RSSI display – RSSI + LQ. For custom builds only
* OSD    - Speed can be displayed in meters per second. For custom builds only
* OSD    - Default MSP Serial Speed increased – 50% increase in screen element refresh
* OSD    - Pilot Icon – GUI supported support for a customised pilot image icon to be displayed instead of callsign
* OSD    - Alternative Efficiency display option via config.h - mah used per km/mile travelled.
* GUI    - LM35 temperature calibration can now be completed from the GUI
* GUI    - Screen character brightness can be set from the GUI
* GUI    - GPSTIME support – home timezone can be set. Default is UTC. Note Summer time is not compensated for
* GUI    - Ardupilot/PX4 – Mavlink component id can be amended for custom builds
* GUI    - Ardupilot – Support for autoconfiguring of Mavlink if possible with significantly improved refresh speeds.
* GUI    - Many improvements to make screen preview approximation closer to actual.
* BUG    - Glideangle bugfix resolved 
* BUG    - Crosshair support for GPS/Non GPS standalone OSD 
* FONT   - Font files updated to support features 
* FONT   - Bold font file significantly updated to a more modern, digital and fresher look. 

---

Key Improvements for `R1.8`:-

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
* OSD    - PX4/APM - support for system messages
* OSD    - PX4/APM - support for more copter modes
* OSD    - PX4/APM - initial support for ultrasonic sensor LIDAR
* OSD    - GPSOSD - RC TX config + PWM/PPM select for AEROMAX OSD hardware
* OSD    - GPSOSD - HDOP display option
* OSD    - GPSOSD – Auto re-calibrate home and altitude whilst waiting launch
* OSD    - GPSOSD – Improved accuracy for home location setting
* OSD    - GPSOSD – Improved accuracy for home altitude setting
* OSD    - GPSOSD – Amended config.h - more options available
* OSD    - GPSOSD – Improved startup status indication
* OSD    - BETAFLIGHT – support for MSP boxid changes
* OSD    - xFLIGHT – Wind direction indicator  
* OSD    - xFLIGHT – FC version displayed on home page
* OSD    - Configurable from GUI - automatic battery cell count and alarms  
* OSD    - Configurable from GUI - GPS alt and BARO alt
* OSD    - Configurable from GUI - efficiency and average efficiency
* OSD    - Configurable from GUI - max speed, max distance and total distance
* OSD    - Configurable from GUI - display with major digits masked "XXX.DDDDDDD"
* OSD    - Configurable from GUI - disable alarms (set to 0)
* OSD    - Configurable from GUI - RSSI from RX channel
* OSD    - Configurable from GUI - Audio Vario deadband and throttle cut
* OSD    - Configurable from GUI - Vario bar size for increased resolution
* OSD    - OSD support for Holybro PDB
* OSD    - OSD support for ImpulseRC hardware
* OSD    - Significantly improved AUTO DETECT for NTSC/PAL. Live autoswitching
* OSD    - AEROMAX hardware - support for full KK barometric audiovario
* OSD    - added option to disable flight timer (set timer to 0)
* BUG    - MAVLINK incorrect distance calculation
* BUG    - flight summary shown briefly in some scenarios. 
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
* GUI    - Set baud rate to 56k after flashing ardupilot/px4 

---

Interim patch update improvements for `R1.7.4.1`:-

* OSD    - GPSOSD – Auto re-calibrate home and altitude whilst waiting launch
* OSD    - GPSOSD – Improved accuracy for home location setting
* OSD    - GPSOSD – Improved accuracy for home altitude setting
* OSD    - GPSOSD – Amended config.h - more options available
* OSD    - GPSOSD – Improved startup status indication
* OSD    - Support for Holybro PDB
* OSD    - MASKGPSLOCATION - display with masked digits "XXX.DDDDDDD" still find missing aircraft
* OSD    - added option to disable flight timer (set timer to 0)
* BUG    - MAVLINK incorrect distance calculation
* BUG    - flight summary shown briefly in some scenarios. Stays until re-armed (MAVLINK) or 30 secs elapses (GPSOSD)
---

Interim patch update improvements for `R1.7.3`:-

* OSD    - iNAV – access FC settings from menus if FC supports CMS
* BUG    - PX4 channel and rssi re-assignments
* BUG    - GPS Ublox rare case bugfix
* BUG    - alarms from FC when not used bugfix
* BUG    - Audiovario sometimes stay one when should be off
* OSD    - allow max and total distances together
* OSD    - additional config.h options for GPSOSD users
* DEV    - VTX support for testing
* GUI    - More pre-compiled options for GUI users

---

Interim patch update improvements for `R1.7.2`:-

 * BUG    - APM/PIXHAWK channel re-ordering
 * BUG    - APM/PIXHAWK inconsistent home altitude setting
 * BUG    - Amperage not working whaen using Amperage via FC, Vlotage via OSD
 * OSD    - PX4 support
 * OSD    - BETAFLIGHT/CLEANFLIGHT voltage meter amendments to support changes
 * OSD    - FAILSAFE display for FC supporting it via MSP. Different to RTH
 * OSD    - AUTOSUMMARY - only display values which are not zero
 * OSD    - DEBUG screen available in OSD menu
 * OSD    - Climb rate values can be displayed instead of graphical slider
 * OSD    - Climb rate alarm
 * OSD    - Audio Vario using FC baro or GPS. Requires circuit connected to RSSI pin
 * OSD    - Audio Vario using MS5611 baro I2C. Same as KK VARIO. Requires circuit connected to RSSI pin
 * OSD    - AHI manipulation options - invert

---

Key Improvements for `R1.7`:-

 * GUI    - Introduction of new Chrome GUI
 * GUI    - Ability to flash precompiled HEX files. Arduino no longer required for default installations
 * OSD    - Display throttle uS instead of % for adjustment of alt hold. Enable in advanced menu
 * OSD    - Display hold icon when in 1D altitude hold only
 * OSD    - Display TEXT indicator instead of icon for flight modes  (enable in config.h)
 * OSD    - Ability to save Looptime/Pidcontroller/Profile must be now be enabled in config.h
 * OSD    - Additional efficiency display options (added to config.h)
 * OSD    - Reset home at arm improvements for MAVLINK/LTM
 * OSD    - Andromeda support (www.multiwiicopter.com)
 * OSD    - RACEFLIGHT support (pending test confirmation)
 * OSD    - MAHOWII support
 * OSD    - Distance, Altitude and speed alarms can be disabled
 * OSD    - Improve font write reliability
 * OSD    - iNAV support for waypoint indicators
 * OSD    - iNAV support for AIRMODE indicator
 * OSD    - AHI pitch and roll scaling
 * OSD    - RC YAW Expo configuration available via menus. Beta/Clean flight
 * OSD    - Betaflight Canvas Mode support. Awesome full FC tuning capability via OSD
 * OSD    - NAZA control modes support - MANU/ATTI/GPS ATTI
 * OSD    - Support for various AB7456 airbot chip implementations  
 * OSD    - Support for latest Arduino IDE  
 * OSD    - Significantly improved camera auto detection.  
 * OSD    - PDOP value introduced for improved homefix setting with a GPS OSD using UBLOX.  
 * OSD    - Option to disable TEXT alarm messages via the OSD menu  
 * OSD    - OSD support for FC using faster I2C instead of serial - from JFLYPER  
 * OSD    - OSD support for up to 16 TX channels  
 * OSD    - Dedicated Efficiency display  displayed in decimal format  
 * OSD    - long distance and negative altitude support. Default for fixedwing 
 * OSD    - Support for power Efficiency 
 * OSD    - Additional hardware support - OSD's without MAX hardware reset line connected 
 * OSD    - Low voltage hysteresis filter for short high throttle situations  
 * OSD    - Support for MAVLINK/APM/PIXHAWK
 * OSD    - GPS OSD mode home set improvement - higher sat counts and consecutive valid fix required.
 * OSD    - Support for LTM protocol OSD
 * OSD    - Support for KISS OSD
 * OSD    - Support for GPS / NAV PID adjustments - BF FIXEDWING
 * OSD    - Support for servo adjustments - BF FIXEDWING
 * OSD    - Legacy FC version display removed
 * OSD    - Display signal type at startup
 * OSD    - Additional hardware support - kylin 250
 * BUG    - Added simple GPS glitch filter for MAX speed errors from GPS.
 * BUG    - fix for high altitude > 9999.
 * BUG    - fix for negative amperage situations.
 * BUG    - bugfix for resetting of some Betaflight advanced parameters  
 * BUG    - bugfix for MAVLINK issues  
 * BUG    - bugfix for full AHI mode  
 * BUG    - KISS mAH used
 * BUG    - Armed timer bugfix
 * BUG    - Warning message display overwriting
 * CODE   - Quality improvements - tidying 
 * CODE   - Memory improvements - significant memory savings

---
 