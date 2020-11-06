---

UNDER DEVELOPMENT !!!!

## User Guide - Index 

<Li>GUI - controls<br>
<Li>GUI - configuration options<br>
<Li>GUI - configurable screen layouts<br>
<Li>GUI - screen elements available for display<br>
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

<b>Change Font</b>
<li>Select one of the bundled fonts ready for upload. </li>

<b>Upload Font</b>
<li>Uploads current loaded fontfile from the GUI into the OSD</li>

<b>Edit Font</b>
<li>Edit / save / load a custom font file</li>

<b>Logo editor</b>
<li>Create your own custom pilot icon!</li>

<h3>OSD Controls</h3>

<b>Read</b>
<li>Reads values from OSD into the GUI  (including screen layouts) </li>

<b>Write</b>
<li>Updates the OSD with values set in the GUI (including screen layouts) </li>

<b>Default</b>
<li>Resets the board to OSD default settings </li>

<b>Restart</b>
<li>Restarts the OSD - sometimes required after saving changes </li>

<h3>LOG Player</h3>

<li>Play pre-recorded serial captures - for flight replay / troubleshooting </li>


<hr />
<h2>GUI - configuration options</h2>

<b>Voltage</b>
<li>Voltage source – select the source of voltage – from FC or direct to OSD<br>
<li>Auto Detect – Use battery cell count – this uses configured fixed cell count and alarm values for the battery state gauge and alarms.<br>
<li>Auto Detect – Autodetect cell count / alarm – this autodetects the number of cells and determines alarm voltage based upon the autodetect cell alarm voltage.<br>
<li>Voltage adjust - use this to adjust the displayed voltage to match the actual battery voltage. Note if voltage is taken from the flight controller this adjustment is not applicable. Note increasing the value in the GUI increases the OSD value displayed. Verify voltage is correct in the aircraft as it may be influenced by the variations in the 5v supply between USB programmer and the aircraft<br>
<li>Battery icon - shows static or remaining capacity battery icon<br>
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
<li>Display every 4 seconds every minute - when enabled in screen layout.<br>
<li>Display pilot icon – disables pilot icon instead of text.<br>
<br>
<b>Display</b>

<li>Timer 1 - Choose on time, fly time,  dual on / fly time or estimated time remaining (requires Amperage draw / battery alarm capacity)<br>
<li>Timer 2 - Choose on time, fly time,  dual on / fly time or estimated time remaining (requires Amperage draw / battery alarm capacity)<br>
<li>Metric or Imperial for units of display and measurements<br>
<li>Text alarms – enable/disable prominent alarm messages such as “Low Voltage” <br>
<li>Throttle display type - shows PWM throttle value or %<br>
<li>Vario indicator size – single character or multiple rows for increased resolution<br>
<li>Map mode – display aircraft, home or both positions as a map relative to launch<br>
<li>GPS Display type - enables masking of major GPS digits with false values for privacy.<br>
<li>GPS time zone - enables correction from UTC if required.<br>
<li>Flight date/time  – displays date and time at arming for record of flight. Where supported<br>
<li>High res altitude  – displays altitude in xx.x format when lower than threshold<br>
<li>Flight mode display  – displays mode in icon or test format – MSP based FC only<br>
<li>Brightness  – reduce opacity of black and white OSD text<br>
<br>

<b>Other</b>
<li>Analog sensor type – 1.1v is more accurate, but mandatory to use 5v for > 4s or if using direct analog RSSI or current sensors<br>
<li>Video signal - select AUTODETECT, NTSC or PAL to match your Camera. PAL enables larger screen element area.<br>
<li>Statistics – show statistics for full flight or since armed<br>
<li>Fixedwing alt/heading - enables use of BARO and MAG data instead of GPS. GPS is default and previously always used for OSD<br>
<li>Automatic antenna tracker - enables use of Virtualpilot Sentinel antenna trackers. First line of OSD is unavailable for OSD data<br>
<li>Custom development - for developer specified use<br>


<b>LAYOUT</b>
<li>OSD screen switch - choose to enable screen switching by FC OSD switch function (2 layouts) or RC channel (3 layouts) <br>
<li>RC channel – channel used for Screen switch if enabled<br>
<br>

<b>GPS OSD</b>
<li>Transmitter type – select transmitter  channel ordering for GPS OSD if using RC  input<br>
<li>Transmitter reverse – channel reversing if needed for GPS OSD if using RC  input <br>
<li>RC source – for Aeromax OSD users – specify RC channel input type – PWM or  PPM<br>
<br>

<b>Mavlink</b>
<li>Mavlink system id – must match id of FC. Default is 1 <br>
<li>Mavlink alarm threshold – display mavlink alarms up to the value specified. E.g. only emergency or info - all <br>
<li>Mavlink autoconfigure – attempts to autoconfigure FC for optimum settings – APM only <br>
<li>Transmitter type – select transmitter  channel ordering for GPS OSD if using RC  input<br>
<li>Transmitter reverse – channel reversing if needed for GPS OSD if using RC  input <br>
<br>

<b>HUD</b>
<li>Sidebar height – adjust height of HUD sidebars <br>
<li>Sidebar width – adjust separation of sidebars<br>
<li>AHI minor – enable smaller AHI secondary bars<br>
<br>

<b>Alarms</b>
<li>Setting to 0 disables alarm<br>
<li>Distance Alarm - use this to set alarm warning for max distance</b>
<li>Altitude Alarm - use this to set alarm warning for max altitude</b>
<li>Speed Alarm    - use this to set alarm warning for max speed<br>
<li>Timer  Alarm   - use this to set alarm warning for timer (in minutes)<br>
<br>

<b>Custom</b>
<li>Audio vario deadband – if not zero, creates an area of no sound around horizontal flight<br>
<li> Audio vario throttle switch – if throttle is above this value, audio vario is suppressed as under power. 1000 always off, 2000 always on <br>
<li> AUX sensor calibration – temperature probe or airspeed sensor <br>
<br>


<b>VTX</b>
<li>Adjust VTX values for supported FC<br>
<br>

<hr />
<h2>GUI - configurable screen layouts</h2>
<b>Understanding the concept of how it works</b>
<li>Elements are enabled / disabled on the screen editor<br>
<li>1, 2 or 3 layouts can be uploaded to OSD<br>
<li>OSD supports using an RC channel (3 screens) or older OSD switch (2 Screens)<br>
<li>Use the layout editor to create a layout that is available to the OSD to use<br>
<li>Fields can be enabled or disabled per layout using the editor switches<br>
<li>Fields can be moved around by click / drag of the screen item<br>
<li>Middle mouse click on screen item selects the corresponding switch to enable/disable<br>
<li>Predefined layout templates can be used to help in creating your preferred layouts<br>
<li>NOTE PAL users can optionally specify PAL in "other" tab for a larger screen area. Not usually required.<br>
<br>
SAVE settings to file<br>
<li>Saves the settings to file for backup<br>
<br>
LOAD settings from file<br>
<li>Loads settings from a previously backed up file<br>
<br>

<hr />
<h2>GUI - Screen Elements</h2>

<li>Direction to home : Arrow pointing to launch location<br>
<li>Distance : Distance to launch location<br>
<li>Speed : Speed in relation to ground<br>
<li>Angle to home : Heading angle in degrees to launch location<br>
<li>GPS altitude : GPS altitude relative to launch location<br>
<li>Sensor : Sensors active - (MSP FC)<br>
<li>Heading : Current heading angle in degrees<br>
<li>Compass : Visual heading compass<br>
<li>Altitude : Barometric altitude relative to launch location. GPS if not available<br>
<li>Vario : Graphical vario indicator<br>
<li>Throttle : Throttle position. % or PWM value<br>
<li>Timer 2 : Selectable timer - on / flight / remaining<br>
<li>Timer 1 : Selectable timer - on / flight / remaining<br>
<li>Armed Status : Armed / disarmed status. 2 line centered FC message (Mavlink FC)<br>
<li>Pitch Angle : FC pitch angle in degrees<br>
<li>Roll Angle : FC roll angle in degrees<br>
<li>Latitude : GPS latitude in DDD.MMMMM<br>
<li>Longitude : GPS longitude in DDD.MMMMM<br>
<li>RSSI : RSSI % value - choice of sources<br>
<li>Temperature : Temperature from direct attached OSD sensor or FC (Mavlink FC) <br>
<li>Voltage - main : Main battery Voltage - choice of sources<br>
<li>Voltage - video : Video battery voltage from OSD directly connected input<br>
<li>Amps : Instantaneous current draw - choice of sources<br>
<li>mAh : Milliamp hours consumed<br>
<li>AHI-horizon : Artificial horizon<br>
<li>AHI-sidebars : Graphical Speed and Altitude indicators <br>
<li>Gimbal : Gimbal active status (MSP FC)<br>
<li>GPS time : GPS time in UTC HH:MM:SS<br>
<li>Mode : Flight mode. Text or graphical icon<br>
<li>Map Mode distance : Map scale when in map / radar modes<br>
<li>Map Mode center : Enable map mode<br>
<li>AP status : Status field - RTH / Waypoints.  AUTOTRIM /AUTOTUNE (iNAV)<br>
<li>Watts : Instantaneous power consumption in Watts<br>
<li>Glidescope : Grahical glidescope indicator landing assit<br>
<li>Call Sign : User callsign <br>
<li>Climb Rate : Rate of climb (numerical vario)<br>
<li>Efficiency : Instantaneous Watts per kmh / mph<br>
<li>Avg Efficiency : Milliamp hours used per minute of flight time<br>
<li>AIR speed : Air speed from FC<br>
<li>MAX Speed : Max speed during flight<br>
<li>Total Distance : Total distance recorded during flight<br>
<li>WIND Speed : Wind speed from FC (Mavlink).Wind direction (MSP/Mavlink)<br>
<li>Max Distance : Max distance from launch during flight<br>
<li>GPS - DOP : GPS DOP value<br>
<li>ADSB : Distance/altitude/direction to nearest ADSB aircraft. Alternatively buddyflight. Mavlink FC<br>
<li>VTX : VTX channel/power/band for KISS and hardware OSD VTX<br>
<li>Cell voltage : Individual cell value calculated from main battery voltage<br>
<li>PID tuning : RPY values for inflight tuning (BF / iNav)<br>
<li>Custom : For development / user specific features<br>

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

