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

