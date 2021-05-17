## Description

The aim of this project is to use UWB and Bluetooth to localize a person within a few rooms in a location while minimizing the number of nodes required. 

## Key Performance Indicators


1. ~20cm Localization Accuracy: <br />
	Using UWB, the network is able to localize ‘tags’ (mobile devices) to a fine grain ranging accuracy of at least 20cm. Using RSSI ranging for additional course grain ranging (~2m accuracy). 

2. Minimizing the nodes required for localization: <br />
	Using less than 8 nodes to accurately localize a tag, allowing for at-least 2 tags to be tracked simultaneously. 

3. Persistent BLE Mesh provisioning: <br />
	Once provisioned, the nodes are required to remember their association to the BLE mesh network. That is, power cycling the device should allow for the device to reconnect to the mesh without needing to be re-provisioned (Mesh key retained in non-volatile memory).  

4. Scalability for tag tracking: <br />
	Implementing a base framework, such that multiple tags can be tracked. Using Reverse Time Difference of Arrival (RTDOA), with active (sends UWB signals) static nodes and a passive (Only receives UWB signals) tags, where the the tag would compute ranging data and relay it back using the mesh network back to a base station. TODO: Change this to not mention RTDoA

5. Web-Dashboard to display localization map and ranging information: <br />
	Location of tags able to be seen on web dashboard in close to real time (~2s update time)

## System Overview 



## Sensor Integration



## Wireless Network Communication

## Algorithms Used <br />
UWB Ranging Algorithm: Reverse Time Difference of Arrival (RTDOA).  <br />

RSSI Ranging Algorithm: Multi-lateralisation with weighted Kalman filtering.  <br />