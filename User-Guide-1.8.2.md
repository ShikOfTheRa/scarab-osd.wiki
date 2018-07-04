---

WORK IN PROGRESS !!!

## User Guide - Index 

<Li>GUI - controls<br>
<Li>GUI - configuration options<br>
<Li>GUI - configurable screen layouts<br>
<Li>GUI - FC emulator<br>
<Li>OSD - accessing the built in OSD menu<br>
<Li>OSD - additional configuration settings<br>
<Li>LINKS - helpful FPV community reference info<br>

<hr />
<h2>GUI - controls</h2>

<h3>Controls and communication</h3>

<b>Comm port</b>
<li>Select the communications port for the OSD </li>

<b>Baud Rate</b>
<li>The default baudrate is normally 115200 </li>
<li>Use 57600 for Mavlink based systems such as Ardupilot/APM/PX4 </li>

<b>Passthrough</b>
<li>If connecting through a supporting FC, enable this </li>
<li>Select the appropriate UART the OSD is connected to </li>

<h3>FONT Tools</h3>

<b>Edit Font</b>
<li>Editor for currently loaded font file </li>

<b>Write Font</b>
<li>Uploads fontfile from the GUI into the OSD </li>

<b>Load Font</b>
<li>Browse for an alternative font file to load into the GUI </li>

<h3>OSD Controls</h3>

<b>Read</b>
<li>Reads values from OSD into the GUI  (including screen layouts) </li>

<b>Write</b>
<li>Updates the OSD with values set in the GUI (including screen layouts) </li>

<b>Default</b>
<li>Resets the board to OSD default settings </li>

<b>Restart</b>
<li>Restarts the OSD - sometimes required after saving changes </li>

<hr />
<h2>GUI - configuration options</h2>

<b>Voltage</b>
<li>Voltage source – select the source of voltage – from FC or direct to OSD<br>
<li>Auto Detect – Use battery cell count – this uses configured fixed cell count and alarm values for the battery state gauge and alarms.<br>
<li>Auto Detect – Autodetect cell count / alarm – this autodetects the number of cells and determines alarm voltage based upon the autodetect cell alarm voltage.<br>
<li>Voltage adjust - use this to adjust the displayed voltage to match the actual battery voltage. Note if voltage is taken from the flight controller this adjustment is not applicable.<br>
<li>Voltage alarm - if not using autodetect, set this to the voltage at which you require the battery voltage to start to flash.<br>
<br>
<b>Amperage</b>
<li>Amperage – direct connect - select this for Amperage values from sensor connected directly to OSD.<br>
<li>Amperage – use FC - select this for Amperage values from FC.<br>
<li>Amperage – use virtual - select this to use a software estimation of calibrated current draw against throttle position.<br>
<li>Amps zero adjust - use this to set the correct idle / zero current draw displayed<br>
<li>Amps adjust - use this to set the correct current draw displayed at mid throttle<br>
<li>mAh Alarm - use this to set alarm warning for bat capacity. Zero is disabled<br>
<li>Amp Alarm - use this to set alarm warning for Current draw. Zero is disabled<br>
<li> !! NOTE !! - remember to select 5v reference if using direct Amperage<br>
<li> !! NOTE !! - see guide for how to calibrate<br>
<br>
<b>RSSI</b>
<li>RSSI source – direct analog – use analogue voltage connected to OSD.<br>
<li>RSSI source – direct RSSI – use PWM RX signal connected to OSD.<br>
<li>RSSI source – from FC – use RSSI value from FC.<br>
<li>RSSI source – RC channel – use RX channel from FC.<br> 
<li>RSSI channel – channel when using source = RC channel.<br>
<li>RSSI alarm - set this to the value at which you require the RSSI value to start to flash<br>
<li>Min - minimum value with TX turned off.<br>
<li>Max - maximum value with TX turned on.<br>
<li> !!NOTE !! - remember to select 5v reference if using direct analog RSSI<br>
<li>!! NOTE !! See guide for how to calibrate<br>
<br>
<b>Display Callsign</b>
<li>Disabled - do not show callsign<br>
<li>Show permanently - always on when enabled in screen layout.<br>
<li>Display every 4 seconds every minute - when enabledin screen layout.<br>
<br>
<b>Reference Voltage</b>
<li>You must select this if you wish to use > 4s<br>
<li>You must select this if you wish to use HW current sensor or Analogue RSSI<br>
<li>!!NOTE!! This requires a smooth power supply to the OSD when enabled<br>
<br>
<b>Other</b>
<li>Video signal - select AUTODETECT, NTSC or PAL to match your Camera<br>
<li>Transmitter type – select transmitter  channel ordering for APM/PX4/MAVLINK <br>
<li>Mavlink system id – must match id of FC. Default is 1 <br>
<li>Test alarms – enable/disable prominent alalrm messages such as “Low Voltage” <br>
<li>Throttle display type - shows PWM throttle value or %<br>
<li>Vario indicator size – single character or multiple rows for increased resolution<br>
<li>Metric or Imperial for units of display and measurements<br>
<li>Transmitter reverse – channel reversing if needed for APM/PX4/MAVLINK <br>
<li>Battery Health icon - shows static or remaining capacity battery icon<br>
<li>Statistics – show statistics for full flight or since armed<br>
<li>Map mode – display aircraft, home or both positions as a map relative to launch<br>
<li>Analog sensor type – 1.1v is more accurate, but mandatory to use 5v for > 4s or if using direct analog RSSI or current sensors<br>
<li>Audio vario deadband – if not zero, creates an area of no sound around horizontal flight<br>
<li> Audio vario throttle switch – if throttle is above this value, audio vario is suppressed as under power. 1000 always off, 2000 always on <br>
<br>
<b>GPS</b>
<li>Display type - enables masking of major GPS digits with false values. Replace these with co-ordinates of the area to find downed aircraft<br>
<li>Fixedwing BARO/ALT - enables use of BARO and MAG data instead of GPS. GPS is default and previously always used for OSD<br>
<br>
<b>LAYOUT</b>
<li>OSD screen switch - choose to enable screen switching by FC OSD switch function (2 layouts) or RC channel (3 layouts) <br>
<li>RC channel – channel used for Screen switch if enabled<br>
<br>
<b>HUD</b>
<li>Sidebar height – adjust height of HUD sidebars <br>
<li>Sidebar width – adjust separation of sidebars<br>
<br>
<b>Alarms</b>
<li>Setting to 0 disables alarm<br>
<li>Distance Alarm - use this to set alarm warning for max distance</b>
<li>Altitude Alarm - use this to set alarm warning for max altitude</b>
<li>Speed Alarm    - use this to set alarm warning for max speed<br>
<li>Timer  Alarm   - use this to set alarm warning for timer (in minutes)<br>
<br>
<b>VTX</b>
<li>Adjust VTX values for supported FC<br>
<br>

<hr />
<h2>GUI - configurable screen layouts</h2>
<b>Understanding the concept of how it works</b>
<li>This is significantly changed in R1.8 – elements are only enabled / disabled on the screen editor instead of additional menu options <br>
<li>1, 2 or 3 layouts can be uploaded to OSD<br>
<li>FC using OSD switch functionality supports 2 layouts, RC channel supports 3<br>
<li>Use the layout editor to create a layout that is available to the OSD to use<br>
<li>Fields can be enabled or disabled per layout using the editor switches<br>
<li>Fields can be moved around by click / drag of the screen item<br>
<li>Middle mouse click on screen item selects the corresponding switch to enable/disable<br>
<li>Predefined layout templates can be used to help in creating your preferred layouts<br>
<br>
SAVE settings to file<br>
<li>Saves the settings to file for backup<br>
<br>
LOAD settings from file<br>
<li>Loads settings from a previously backed up file<br>
<br>

<hr />
<h2>GUI - Elements</h2>
<li>Efficiency - instantaneous Watts per kmh or mph<br>
<li>Avg Efficiency - mAh used per minute of flight time<br>

<hr />
<h2>GUI - FC emulator</h2>
<li>Use this to simulate a MSP class flight controller connected to your OSD (Betaflight, Cleanflight, iNav etc.)<br>
<li>Primarily used for OSD development<br>


<hr />
<h2>Firmware Flasher</h2>
<Li>Easy and quick upload of pre-compiled firmware to OSD!<br>
<Li>Select version, Hardware device, FC or OSD variant and aircraft type<br>
<Li>Key release notes and information is displayed for reference<br>
<Li>Load firmware form online repository<br>
<Li>Click flash and watch the progress<br>
<Li>Alternative option to flash from a local binary<br>
<Li>View and install test releases when available<br>


<hr />
<h2>OSD - accessing the built in OSD menu</h2>
To access the inbuilt OSD menu, with the FC DISARMED:
<li>THROTTLE MIDDLE<br>
<li>YAW RIGHT<br>
<li>PITCH FULL<br>
<br>
To navigate the OSD:<br>
<li>PITCH/ROLL sticks are used to navigate<br>
<li>YAW stick is used to adjust / change values<br>


<hr />
<h2>OSD - accessing the built in FC menu</h2>
Access to the inbuilt FC menu is supported for some FC such as betaflight and iNav. With the FC DISARMED:
<li>THROTTLE MIDDLE<br>
<li>YAW LEFT<br>
<li>PITCH FULL<br>
<br>
To navigate the FC menus, stick settings defined by the FC are used<br>

<hr />
<h2>OSD - additional configuration settings</h2>
<b>config.h</b><br>
Further settings are available in config.h due to :<br>
<li>memory constraints to leave enabled permanently<br>
<li>rarely used<br>
<li>not yet moved to the GUI<br>
<br>
<b>def.h</b>
Advanced settings are available in def.h.<br>
<li>Primarily for developers<br>
<hr />

<h2>LINKS - reference info</h2>

<b>Wiki - [prime source of information](https://github.com/ShikOfTheRa/scarab-osd/wiki)</b>

<b>FAQ - [80% of questions are answered here](https://github.com/ShikOfTheRa/scarab-osd/wiki/FAQ)</b>

