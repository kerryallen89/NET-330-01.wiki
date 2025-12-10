# Lab 9-2: Build-a-Network Challenge 2 - BGP

This lab is an extension from Challenge 1.  The goal is to use BGP to extend network connectivity to a Partner Network and a Customer Network

## Config Needed

### Additional Work on BTV Router:
````
enable
configure terminal
interface FastEthernet0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
exit 
ip route 0.0.0.0 0.0.0.0 192.168.2.1
router ospf 1
network 192.168.2.0 0.0.0.3 area 1
default-information originate
redistribute ospf 1
exit
router bgp 1010
redistribute ospf 1
````
### Configuring Vermont ISP Router
````
enable
configure terminal
hostname Vermont-ISP
interface fa0/0
ip address 192.168.1.1 255.255.255.252
no shutdown
interface fa0/1
ip address 192.168.2.1 255.255.255.252
no shutdown
exit
router bgp 1010
neighbor 192.168.1.1 remote-as 2054
network 10.10.52.0 mask 255.255.255.0
````
### Configuring Pacific ISP Router
````
enable
configure terminal
hostname Pacific-ISP
router bgp 2054
neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132
network 192.168.1.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
network 192.168.3.0 mask 255.255.255.252
interface fa0/0
ip address 192.168.1.2 255.255.255.252
no shutdown
interface fa0/1
ip address 192.168.3.1 255.255.255.252
no shutdown
interface se0/1/0
ip address 192.168.4.1 255.255.255.252
no shutdown
````
### Configuring Partner Co Router
````
enable
configure terminal
hostname Partner-Co
router bgp 34908
neighbor 192.168.3.1 remote-as 2054
network 192.168.3.0 mask 255.255.255.252
network 10.16.6.0 mask 255.255.255.0
interface fa0/0
ip address 192.168.3.2 255.255.255.252
no shutdown
interface fa0/1
ip address 10.15.6.1 255.255.255.0
no shutdown
````
### Configuring Customer Co Router
````
enable
configure terminal
hostname Customer-Co
interface se0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
interface fat0/0
ip address 10.200.24.1 255.255.255.0
no shutdown
router bgp 5132 
neighbor 192.168.4.1 remote-as 2054
network 192.168.4.0 mask 255.255.255.252
network 10.200.24.0 mask 255.255.255.0
````
## Screenshots

### Screenshot of `sh ip route` on Pacific ISP

<img width="571" height="433" alt="image" src="https://github.com/user-attachments/assets/54289500-b44a-413f-9de1-0880cd9322d6" />

### Screenshot of `sh ip route` on Vermont ISP

<img width="560" height="427" alt="image" src="https://github.com/user-attachments/assets/ab88a93d-bbef-4d6c-86d2-70de3280eb28" />

### Screenshot of `sh ip route` on BTV-Router

<img width="571" height="444" alt="image" src="https://github.com/user-attachments/assets/cd2b7cf0-3c6d-4ba0-bee1-0b796cb8ae39" />

### Screenshot of Customer PC pinging Data-Center Station

<img width="757" height="156" alt="image" src="https://github.com/user-attachments/assets/acedbf06-8a27-40e7-be96-8e0ced0e06a2" />
