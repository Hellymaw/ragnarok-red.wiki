# Progress as of 17/05/2021

## BLE Mesh

Currently all nodes are able to provisioned to be part of a BLE mesh as proxies and relays. Clients are then able to subscribe to a Generic OnOff model on the servers in order to control their LEDs. Currently however, the mesh provisioning is not persistent.

## UWB

DWM1000 has been tested with both Two Way Ranging (TWR) test code and Reverse Time Difference of Arrival (RTDoA) test code. TWR worked well and showed that <20cm ranging accuracy was achievable using UWB. The RTDoA test code showed that some significant modifications to the code will be required.
