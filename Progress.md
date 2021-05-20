# Progress as of 17/05/2021

## BLE Mesh

Currently all nodes are able to provisioned to be part of a BLE mesh as proxies and relays. Clients are then able to subscribe to a Generic OnOff model on the servers in order to control their LEDs. Currently however, the mesh provisioning is not persistent.

## UWB

DWM1000 has been tested with both Two Way Ranging (TWR) test code and Reverse Time Difference of Arrival (RTDoA) test code. TWR worked well and showed that <20cm ranging accuracy was achievable using UWB. The RTDoA test code showed that some significant modifications to the code will be required.

# Progress as of 19/05/2021

## BLE Mesh

Finally cracked persistent BLE mesh keys/settings. Unsure of what I fixed but it works and we take these.

# Progress as of 20/05/2021

## BLE Mesh

Custom Vendor Server/Client model created to handle the publishing/subscribing for sending 2 tag ranging values. Verified as working.
Also a BLE mesh enabled blinky LED was added so that the connection to nodes in the mesh can be visually inspected. This blinky works via the Bluetooth SIG BLE Mesh Generic OnOff Server Model.
