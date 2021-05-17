## Description

The aim of this project is to use UWB and Bluetooth to localize a person within a few rooms in a location while minimizing the number of nodes required. 

## Key Performance Indicators


1. ~20cm Localization Accuracy: <br />
	Using UWB, the network is able to localize ‘tags’ (mobile devices) to a fine grain ranging accuracy of at least 20cm. Using RSSI ranging for additional course grain ranging (~2m accuracy). 

2. Minimizing the nodes required for localization: <br />
	Using less than 8 nodes to accurately localize a tag, allowing for at-least 2 tags to be tracked simultaneously. 

3. Persistent BLE Mesh provisioning: <br />
	Once provisioned, the nodes are required to remember their association to the BLE mesh network. That is, power cycling the device should allow for the device to reconnect to the mesh without needing to be re-provisioned (Mesh key retained in non-volatile memory).  

4. Scalability: <br />
		The node network should be able to track multiple tags throughout the test area. At a minimum, the network should be able to track 2 tags.

5. Web-Dashboard to display localization map and ranging information: <br />
	Location of tags able to be seen on web dashboard in close to real time (~2s update time)

## System Overview 


### Development Board<br />

The hardware used in this project is based on the DWM10001C module. The module contains a DW1000 (Radio IC), an nRF52832 and a 3-axis accelerometer. The module is implemented on the DWM1001 development board as a complete package. <br />

### Hardware Architecture Diagram<br />

## Sensor Integration
![](http://mynewt.apache.org/latest/_images/mesh_topology.jpg)


## Wireless Network Communication

## Algorithms Used <br />
UWB Ranging Algorithm: Reverse Time Difference of Arrival (RTDOA).  <br />

RSSI Ranging Algorithm: Multi-lateralisation with weighted Kalman filtering.  <br />