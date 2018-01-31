---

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
<li>Select the communications port for the OSD</li>

<b>Baud Rate</b>
<li>The default baudrate is normally 115200</li>
<li>Use 57600 for Mavlink based systems such as Ardupilot/APM/PX4</li>

<b>Passthrough</b>
<li>If connecting through a supporting FC, enable this</li>
<li>Select the appropriate UART the OSD is connected to</li>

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
<li>Main Voltage – select the source of voltage – FC or direct to OSD<br>
<li>Auto Detect – Use battery cell count – this uses configured fixed cell count and alarm values for the battery state gauge and alarms.<br>
<li>Auto Detect – Autodetect cell count / alarm – this autodetects the number of cells and determines alarm voltage based upon the autodetect cell alarm voltage.<br>
<li>Voltage adjust - use this to adjust the displayed voltage to match the actual battery voltage. Note if voltage is taken from the flight controller this adjustment is not applicable.<br>
<li>Voltage alarm - if not using autodetect, set this to the voltage at which you require the battery voltage to start to flash.<br>
<br>
<b>Amperage</b>
<li>Display Amps - select this if you wish to display the instantaneous Amps draw<br>
<li>Display mAh - select this if you wish to display the cumulative mAh consumed during flight<br>
<li>If neither FC or Virtual are selected, the OSD will use analogue input on OSD<br>
<li>Use virtual sensor - select this instead of default hardware sensor to use a software estimation of calibrated current draw against throttle position.<br>
<li>Use FC Amperage - select this instead of deafault hardware sensor to Amerage values from Flight Controller .<br>
<li>Amps adjust - use this to adjust the Amps drawn value. It is recommended to adjust for accuracy against an Ampmeter around 50% <li>Zero adjust - use this to adjust the Amps drawn when the copter is idle<br>
throttle with a Multicopter<br>
<li>x100 mAh Alarm - use this to set alarm warning for bat capacity. 10 = 1000mah<br>
<li>Amp Alarm - use this to set alarm warning for Current draw<br>
<li>CAL Button - use this if you have a HW current sensor to set correct values<br>
<li> !!NOTE !! - remember to select 5v reference if using analog RSSI<br>
<li>!! NOTE !! See guide for how to calibrate<br>
<br>
<b>RSSI</b>
<li>Display RSSI - select this if you wish to display RSSI on the OSD.<br>
<li>If neither FC or PWM are selected, the OSD will use ANALOGUE RSSI from a RX directly connected to the OSD<br>
<li>Use FC - select this if you wish to to use the RSSI value from the Flight Controller instead of the OSD. The FC must configured to support this<br>
<li>Use PWM - select this if you wish to use the PWM RSSI value from a RX connected directly to the OSD<br> 
<li>To use an RC channel, select "Use PWM" and configure RCRSSI in config.h<br>
<li>RSSI alarm - set this to the value at which you require the RSSI value to start to flash<br>
<li>SET (Min) - click this to calibrate RSSI minimum value with TX turned off<br>
<li>SET (Max) - click this to calibrate RSSI maximum value with TX turned on<br>
<li> !!NOTE !! - remember to select 5v reference if using analog RSSI<br>
<li>!! NOTE !! See guide for how to calibrate<br>
<br>
<b>Reference Voltage</b>
<li>You must select this if you wish to use > 4s<br>
<li>You must select this if you wish to use HW current sensor or Analogue RSSI<br>
<li>!!NOTE!! This requires a smooth power supply to the OSD when enabled<br>
<br>
<b>Display Callsign</b>
<li>You must select this if you wish to use callsign display<br>
<li>Enter the callsign in the Box. Use UPPER CASE and NUMERIC only<br>
<li>Further configuration options are available in config.h<br>
<br>
<b>Other</b>
<li>Select Metric or Imperial units for display and measurements<br>
<li>Select NTSC or PAL to match your Camera<br>
<li>Display Throttle value - shows throttle value<br>
<li>Throttle display type - shows PWM throttle value or %<br>
<li>Battery Health icon - shows battery icon as a fuel gauge<br>
<li>Reset stats after arm - enable this only if you want to show measurements over a single flight instead of whilst battery connected<br>
<br>
<b>Display</b>
<li>Display Flight mode - shows ACRO/HORIZON/RTH/HOLD icon<br>
<li> - Sensors active - also shows sensors if enabled - acc/baro/mag<br>
<li>Display Gimbal - shows icon when gimbal is activated<br>
<li>Display Vario - shows climb / descend rate<br>
<li>Display Altitude - shows the altitude from prime altitude source BARO is used else GPS<br>
<li>Display Timer - displays flight / on timer<br>
<br>
<b>HUD</b>
<li>Display Horizon Bar - shows horizon indicator<br>
<li> - HB - shows additional horizon elevation indicators<br>
<li>Display Sidebars - shows vertical HUD sidebars<br>
<li> - SB scrolling - sidebars scroll in direction of change for altitude and speed<br>
<li> - SB direction - indicator arrows for alternative indicator of direction of change for altitude and speed<br>
<br>
<b>GPS settings</b>
<li>Display GPS - enables sats / direction to home arrow,/ Distance / Speed<br>
<li> - GPS co-ords - displays GPS co-ords<br>
<li> - GPS altitude - display GPS altitude<br>
<li> - Angle to home - displays angle to home in degrees relative to direction heading<br>

<li> - MAPMode 0 - disabled<br>
<li> - MAPMode 1 - map center = aircraft, relative home position displayed on map<br>
<li> - MAPMode 2 - map center = home, relative aircraft position displayed on map<br>
<li> - MAPMode 3 - advanced hybrid combination of mapmodes 2 and 3<br>
<br>
<b>Compass</b>
<li>Display Compass - displays compass / heading indicator<br>
<li>Display Heading - displays heading in -180 +180 degrees<br>
<li> - Heading 360 - displays heading in alternative 0-360 degrees<br>
<br>
<b>Alarms</b>
<li>Distance Alarm - use this to set alarm warning for max altitude. Value is <b>100<br></b><li>Altitude Alarm - use this to set alarm warning for max altitude. Value is <b>10<br></b><li>Speed Alarm    - use this to set alarm warning for max speed<br>
<li>Timer  Alarm   - use this to set alarm warning for timer (in minutes)<br>
<br>
<b>LAYOUT</b>
<li>Using FC OSD switch - choose to enable screen switching by FC OSD switch function<br>
<li>Using RC channel - choose to enable screen switching by a RC channel<br>
<li>OSD ch - in RC channel mode specifies channel used to switch screen<br>

<hr />
<h2>GUI - configurable screen layouts</h2>
<b>Understanding the concept of how it works</b>
<li>Any 3 can be uploaded to OSD<br>
<li>Use the layout editor to create a layout that is available to the OSD to use<br>
<li>Fields can be enabled or disabled<br>
<li>Fields can be moved around<br>
<li>The layout defines the fields available to view<br>
<li>GUI tab switches or OSD menu can be used to optionally turn on/off fields available. Turning off disables field on OSD layouts irrespective of the layout settings<br>
<br>

<b>Controls and what they do</b>

UP/DOWN/LEFT/RIGHT<br>
<li>Click buttons to move the selected field<br>
<br>
TOGGLE<br>
<li>Enables/disables the field on the selected layout. Current status displayed<br>
<br>
TX LOW/MID/HIGH channel control<br>
<li>Will be enabled when using RC channel enabled in Layout tab<br>
<li>Layout assigned to Low / Mid High switch setting<br>
<li>Layouts can be changed using drop down arrow<br>
<li>Approximate simulated layout can be displayed by selecting the radio button associated with the TX switch position<br>
<br>
OSD SWITCH control<br>
<li>Will be enabled when using FC OSW SW enabled in Layout tab<br>
<li>Layout assigned to normal / OSD Switch setting<br>
<li>Layouts can be changed using drop down arrow<br>
<li>Approximate simulated layout can be displayed by selecting the radio button associated with the TX switch position<br>
<br>
WRITE to OSD<br>
<li>Click this to upload to layouts and settings to OSD<br>
<br>
SAVE Layout<br>
<li>Click this to save any edits made to HUD layouts<br>
<br>
SAVE settings to file<br>
<li>Saves the HUD layouts to file for backup<br>
<br>
LOAD settings from file<br>
<li>Loads HUD layouts from a previously backed up file<br>
<br>
Enable SWITCHES<br>
<li>Click this to set all display switches on - useful when OSD disconnected and to assist in planning layouts<br>
<li>NOTE - when complete, select EXIT to avoid saving switch settings<br>


<hr />
<h2>GUI - FC emulator</h2>
<li>Use this to simulate a MSP class flight controller connected to your OSD (Betaflight, Cleanflight, iNav etc.)<br>
<li>Primarily used for OSD development<br>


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

<h2>LINKS - helpful FPV community reference info</h2>

<b>How to - [video guide to the OSD menu from DEET]
(http://youtu.be/pd_PXnG_PkI)</b>

<b>How to - [connecting to CLEANFLIGHT FC from Tr3TopFlyer]
(https://drive.google.com/file/d/0B2MInRUrbpWxUjdmdXJIWkRZY0k/view?usp=sharing)</b>

<b>How to - [flash the MW OSD firmware to your OSD]
(https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/FirmwareFlashing.md)</b>

<b>How to - [alternative way to access frsky via telemtry from Jindalee10368] 
(http://vk4ghz.com/mwosd-display-rssi-via-spare-radio-channel/)</b>


