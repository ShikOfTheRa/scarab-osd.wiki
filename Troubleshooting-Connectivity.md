DEBUG display paprmaters
  * RC    - RC channels PPM Value. 1500 means probably not receiving any data.
  * ANAL  - Analog input values in order of BAT1/BAT2/AMPS/RSSI/TEMP.
  * PWM   - PWM input values in order of RSSI / AEROMAX OSD PPM input.
  * D0-D4 - Developer value - test values.
  * SAT   - Number of satellites received.
  * ARM   - Armed status. 
  * Loop  - Number of times the OSD runs its routines per second.
  * RX    - Number of bytes received on serial port per second.
  * PKT   - Number of valid data packets of data received per second.
  * MEM   - Developer value - amount of free volatile memory available. Not Program memory.   

---

Troubleshooting : RX - count of RX data receive per second. 
  * A non zero value here means data is being received from connected device such as Flight Controller or GPS. 
  * This usually means the cabling is correct although watch for two things connected at same time. 
  * Only one tx line can be connected to one or more rx lines at same time. 
  * It does not mean it is the correct baud rate or that data is valid. 
  * Use this value simply to verify that it is connected and receiving data.

Troubleshooting : PKT - count of valid packets of data received per second. 
  * A non zero value means that the OSD is receiving valid data packets. 
  * This usually means everything is working correctly. 
  * It does not mean it is receiving all the information required for all features.

NOTE: OSD must also be configured for the correct device it is connected to.
  * enable both //DEBUG 4 and //APM if using a MAVLINK based Flight Controller. 
  * The default one within firmware flasher is for MSP based systems only. 
---

