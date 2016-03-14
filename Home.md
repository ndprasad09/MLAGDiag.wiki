_**Welcome to the MLAGDiag wiki!**_


This is simple diagnosis tool to debug MLAG configurations across different Extreme network gears. The project is written in python with inbuilt default python library sqllite. 

This project is in initial stage of development. This page will be updated soon as the project proceeds. 

# Data Model

The data is contained in two tables - MLAGPeer and PortInfo . The field values of each are as follows 

### MLAGPeer
SwitchID      - A Logical Index for the switch  
ISCID         - A Logical Index for the ISC information  
ISCPort       - The DUT port that is connected to the peer  
MLAGPeerName  - The name given to the MLAG Peer associated with the ISC  
VRName        - VR in which the ISC is present  
PeerIPAddress - IP Address of the Peer  
ISCVlanName   - ISC Vlan Name  
ISCIP         - IP Address of the ISC Vlan  
ISCVlanTag    - Tag of the ISC Vlan  
ChkPtStatus   - Check point Status of the MLAG Peer  
AuthMethod    - Authentication method of the MLAG  switch pair  
NumMLAGPorts  - Number of MLAG Ports in the MLAG Switch Pair  

### PortInfo
SwitchID      - A Logical Index for the switch  
ISCID         - A Logical Index for the ISC information  
PortID        - Port number  
MLAGID        - MLAG Identifier  
VlanName      - Member vlan Name  
VlanTag       - Vlan Tag Value  
Tagged        - Is the port added as tagged to the Vlan 1 if it is tagged, 0 if it is untagged  


---------------------------------------------------------------------------------------------------------------------
**Issues Need to Address:**

1. The script works fine when number of ports in ISC vlan is just one. What if more than one port is present, how to identify the ISC port? Need to address this.
2. The script works fine multi MLAG peer if both the peers are in same VR. If peers are in different VR, how to assign unique ISC ID for the peer. Need to address this.
Note: Presently ISC ID is generated based on local and peer IP address.

---------------------------------------------------------------------------------------------------------------------