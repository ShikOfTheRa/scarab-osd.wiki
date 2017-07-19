DEBUG display paprmaters
  * RC    - RC channels PPM Value. 1500 means probably not receiving any data.
  * ANAL  - Analog input values in order of BAT1/BAT2/AMPS/RSSI/TEMP.
  * PWM   - PWM input values in order of RSSI / AEROMAX OSD PPM input.
  * D0-D4 - Developer debug test values.
  * SAT   - Number of satellites received.
  * ARM   - Armed status. 
  * Loop  - Number of times the OSD runs its routines per second.
  * RX    - Number of bytes received on serial port per second.
  * PKT   - Number of valid data packets of data received per second.

---

Troubleshooting using DEBUG display parameters

  * RX - count of RX data receive per second. A non zero value means data is being received from connected device such as Flight Controller or GPS. It does not mean it is the correct baud rate or that data is valid. Use simply to verify that it is connected and receiving data
  * PKT - count of valid packets of data received per second. A non zero value means that the OSD is receiving valid data packets. This usually means everything is working correctly. It does not mean it is receiving all the information it needs to operate.


---

2 I have nothing on my display?
  * Ensure your cabling is correct
  * Ensure your PAL/NTSC OSD setting matches your camera setting.
  * If using MinimOSD board make sure your output stage is properly powered.
  * Ensure you do not have blank screen layout selected
  * If using 3 way switch try different position
  * If using FRSKY or other high frequency RSSI, unplug until resolved.
  * Some stups require a consistent ground between camera and OSD video output
  * Check camera compatility documentation
