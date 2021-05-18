## 3.1 System Overview

The system consists of multiple nodes;

* Sensor nodes - these nodes collect environmental (air quality) data and transmit them to the base node via BLE using the later defined data frames. These nodes will also be used for displaying some amount of data, i.e. led colour and blink rate. The sensor nodes also utilise I2C communication to retrieve data from the CCS811 environmental air quality sensor.  
* Base node - this node is responsible for receiving environmental data from the sensor nodes, and sending it to the connected host pc via serial link. This base node will also then be able to transmit to the sensor nodes and display node to indicate room occupancy.
* Display node - in this case, the Particle Argon is a display node, i.e. will receive data via BLE from the base node and display/indicate room occupancy/capacity.  

See below for a block diagram of the overall architecture, abstracted into major hardware blocks:
![BlockDiagram](https://user-images.githubusercontent.com/84297669/118449561-a1774f80-b736-11eb-9cf7-6ea66ce63faa.png) 