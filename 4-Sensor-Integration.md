## 4.1 Sensor Integration

Device   | Sensor | Register Address
---------|--------|-----------------
Thingy52 | CCS811 | 0x5A

**CCS811 (Digital Gas Sensor)**  
This gas sensor is used to measure the CO2 and TVOC levels. The sensor will be read by the Thingy52 at the maximum 4Hz rate.  
The Zephyr library functions will be used to read the sensor values so that individual registers are not required to be read.  
The Thingy52 devices will be placed around the room and measure air-quality using the CCS811. Sensor values will be averaged in the python script for total room CO2 and TVOC levels. 