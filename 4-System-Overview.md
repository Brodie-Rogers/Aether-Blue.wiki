## 4.0 System Overview

The system consists of multiple nodes;

* Sensor nodes - these nodes collect environmental (air quality) data and transmit them to the base node via BLE using the later defined data frames. These nodes will also be used for displaying some amount of data, i.e. led colour and blink rate. The sensor nodes also utilise I2C communication to retrieve data from the CCS811 environmental air quality sensor.  
* Base node - this node is responsible for receiving environmental data from the sensor nodes, and sending it to the connected host pc via serial link. This base node will also then be able to transmit to the sensor nodes and display node to indicate room occupancy.
* Display node - in this case, the Particle Argon is a display node, i.e. will receive data via BLE from the base node and display/indicate room occupancy/capacity.  

See below for a block diagram of the overall architecture, abstracted into major hardware blocks:  
![BlockDiagram](https://user-images.githubusercontent.com/84297669/118449561-a1774f80-b736-11eb-9cf7-6ea66ce63faa.png)  

See below for the flowchart of the PC software:  
![PC software flowchart](https://user-images.githubusercontent.com/84298505/118585144-a510e200-b7db-11eb-88ae-796950168a4e.png)

See below for the flowchart of the Base node:  
![Base Node Flowchart](https://user-images.githubusercontent.com/84298505/118585192-bd80fc80-b7db-11eb-8f40-59df11e7fdf2.png)  

See below for the flowchart of the Sensor node:  
![Sensor Node Flowchart](https://user-images.githubusercontent.com/84298505/118585257-da1d3480-b7db-11eb-8dde-4291d8596203.png)  

