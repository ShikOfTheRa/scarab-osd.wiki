## Installing and configuring OSD firmware

* Purchase and download the [PC GUI configurator](https://www.virtualpilot.co.uk/index.php?route=product/category&path=62) 
* Connect OSD via USB and install any drivers necessary 
* Select Com port
* Click "Flash" Icon, Select firmware from drop down list and click ""Load online hex firmware"
* Click "Flash FW" button 
* Select correct baud rate
* **TAKE NOTE**: Default baud is 115200. For APM/PX4/Ardupilot/MAVLINK it is 57600
* Click "Connect" icon and amend settings as you require
* OSD will require fonts to be uploaded from GUI 
 
***
## QGroundControl - PX4 - Configure the MAVLINK settings
  * Connect to QGroundControl
  * Set SYS_COMPANION to OSD mode (157600 - sets OSD stream at 57600 baud, 8N1) to enable OSD data stream
  * A reboot is required after changing SYS_COMAPNION
  * [PX4 documentation](https://docs.px4.io/en/peripherals/mavlink_peripherals.html)
  * OSD are normally connected to TELEM2 on pixhawk. Others may/will vary. 

***
## Mission Planner - APM - Configure the MAVLINK settings
  * Connect to Mission Planner
  * Go to config/tuning
  * Locate parameters in parameter list
  * Enter / verify the following parameters and save

If you are connecting OSD to telemetry 1 port
  * SERIAL1_BAUD, 57 (telemetry output at 57600)
  * SR1_EXT_STAT, 2 ( 2hz for waypoints, GPS raw, fence data, current waypoint, etc)
  * SR1_EXTRA1, 5 ( 5hz for attitude and simulation state)
  * SR1_EXTRA2, 2 ( 2hz for VFR_Hud data )
  * SR1_EXTRA3, 3 ( 3hz for AHRS, Hardware Status, Wind )
  * SR1_POSITION, 2 ( 2hz for location data )
  * SR1_RAW_SENS, 2 ( 2hz for raw imu sensor data )
  * SR1_RC_CHAN, 5 ( 5hz for radio input or radio output data )

If you are connecting OSD to telemetry 2 port:
  * SERIAL2_BAUD, 57 (telemetry output at 57600)
  * SR2_EXT_STAT, 2 ( 2hz for waypoints, GPS raw, fence data, current waypoint, etc)
  * SR2_EXTRA1, 5 ( 5hz for attitude and simulation state)
  * SR2_EXTRA2, 2 ( 2hz for VFR_Hud data )
  * SR2_EXTRA3, 3 ( 3hz for AHRS, Hardware Status, Wind )
  * SR2_POSITION, 2 ( 2hz for location data )
  * SR2_RAW_SENS, 2 ( 2hz for raw imu sensor data )
  * SR2_RC_CHAN, 5 ( 5hz for radio input or radio output data )

If you are connecting OSD to telemetry 3 port:
  * SERIAL3_BAUD, 57 (telemetry output at 57600)
  * SR3_EXT_STAT, 2 ( 2hz for waypoints, GPS raw, fence data, current waypoint, etc)
  * SR3_EXTRA1, 5 ( 5hz for attitude and simulation state)
  * SR3_EXTRA2, 2 ( 2hz for VFR_Hud data )
  * SR3_EXTRA3, 3 ( 3hz for AHRS, Hardware Status, Wind )
  * SR3_POSITION, 2 ( 2hz for location data )
  * SR3_RAW_SENS, 2 ( 2hz for raw imu sensor data )
  * SR3_RC_CHAN, 5 ( 5hz for radio input or radio output data )

Notes: 
  * 57600 is default serial buad rate recommended when selecting APM / PX4 in config.h
  * Baud rate in OSD and APM/PX4 must match
  * Always try 57600 and 115200 if no data
  * GUI emulator currently only supports MSP - not MAVLINK
  * The same process applies to higher serial ports 4-5

***
## Common GUI settings
  * For Voltage from Flight Controller set "Use Flight Controller" on GUI voltage tab.
  * For Amperage from Flight Controller set "Use Flight Controller" on GUI amperage tab.
  * NOTE: RSSI from Flight Controller is not always implemented correctly in many MAVLINK FC
  * If RSSI from FC does not work, use direct or via FC RC channel. 
  * For Throttle data set Transmitter type on GUI other tab.(1.8 onwards).
  * If required, reverse channels as necessary on GUI other tab.(1.8 onwards).
  * Set MAVLINK SYS ID. Default is 1.(1.8 onwards).


