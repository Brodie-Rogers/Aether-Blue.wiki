## 6.0 Wireless Network Communication

The wireless network model being used for this project is Bluetooth Low-Energy (BLE) implemented as a Broadcast/Observer model.  
Thingy52 sensor nodes will broadcast sensor values to a nRF52840 Dongle at the same rate that sensor values are read from the device.  
The Dongle will serialise the data and send through the PC script which will then display it graphically on a graphical user interface (GUI) and also on a web dashboard such as Tagio.

See below for the system message protocol diagram and utilised data frames:
![Protocol](https://user-images.githubusercontent.com/84297669/118473241-181f4780-b74d-11eb-881d-a01334df8d08.png)  