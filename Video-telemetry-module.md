## Video telemetry module for use with Sentinel AAT tracker

This supports analog video systems using OSD / FC  that DO NOT already have embedded support for Sentinel AAT 
* A minim OSD with telemetry module firmware is inserted between existing OSD and VTX
* One wire to the existing GPS TX out
* Supply voltage and vid in / out are required
* The module Auto detects GPS baud rate
* The module determines the home position, detects launch and sends AAT telemetry data over the video signal
* The module will overlay a small status indicator. 
* in flight loss of GPS data indicator

OSD visible status indicator:
* Flashing * > 2hz = waiting GPS data or fix
* Flashing *   2hz = fix obtained, waiting stable home set position
* No indicator     = ready to launch.
