## 1.0 Project Description

This project aims to implement a room occupancy sensing system that uses on-board Thingy52 environmental sensors to measure the number of people in a room. This project has real-world relevance with current social restrictions in place that limit the number of people allowed in indoor spaces. A series of sensor nodes will be placed around the room and read CO2 and TVOC levels which will be relayed back to a base node using BLE communication and serialised for processing on a PC using a machine learning model to determine the room occupancy.

**Project Extensions**

* A Particle Argon board will be located at the entry door of the room which is being monitored. When the maximum occupancy count of the room is reached, the Argon will display a red LED to notify people not to enter the room and will display a green LED otherwise. The Argon will receive this information from the base node connected to the PC.
* The LEDs on the Thingy52 devices will blink at a rate which is proportional to the current CO2 levels being detected in the monitored room. Faster blinking means that the CO2 levels are higher.
* If maximum occupancy count is reached, the Thingy52 devices will be informed to blink the LED as red or green otherwise.

## 1.1 Project Scenarios

* This project can be implemented in rooms and indoor areas such as small stores where there are restrictions on maximum occupancy at any one time.
* Will alert people outside of room/store whether they can enter the room.
* Will alert people inside of the store whether there are too many people inside and how much CO2 each sensor node is picking up (detecting hotspots).
* Web Dashboard can show CO2/TVOC levels and occupancy count which can be used to monitor multiple rooms/stores from an external monitoring centre if a number of these systems are implemented.