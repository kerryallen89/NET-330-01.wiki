# Lab 9-1: Build-a-Network Challenge 1

For this Activity, you will be configuring a network in Packet Tracer.

Foster 202 Co. has a main office in Burlington and a smaller office in Montreal.  They are connected by a T1 Serial link.

**GOALS**

* Only configure Foster 202 Co. Network - ISP's and Remote Sites are the next lab (Challenge 2)
* Configure Interfaces 
* Configure BTV Multi-Layer Switch VLANs 
* Set up OSPF Routing
* Ping successfully among BTV-User, BTV-DC, and MTL networks

## CONFIG

### BTV-Router

````
enable
configure terminal
hostname BTV-Router
interface fa0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
interface fa0/1
ip address 192.168.2.2 255.255.255.252
no shutdown
interface se0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown
router ospf 1
network 172.16.0.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
exit
copy run start
````
### MTL-Router
````
enable
configure terminal
hostname MTLRouter
interface fa0/0
ip address 172.16.20.1 255.255.0.0
no shutdown
interface se0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
router ospf 1
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.255 area 0
exit
exit
copy run start
````
### BTV-Dist-Multilayer Switch
````
enable
configure terminal 
hostname BTV-Dist-MultiLayerSwitch
ip routing
vlan 5
name BTVUser
exit 
vlan 6 
name BTVDataCenter
exit
vlan 10
name GW
interface vlan 5
ip address 172.16.5.1 255.255.255.0
interface vlan 6
ip address 172.16.6.1 255.255.255.0
interface vlan 10
ip address 172.16.10.2 255.255.255.0
interface fa0/2
switchport mode access
switchport access vlan 5
no shutdown
interface fa0/6
switchport mode access
switchport access vlan 6
no shutdown
interface fa0/1
switchport mode access
switchport access vlan 10
no shutdown
exit
router ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.5.0 0.0.0.255 area 0
````
## Screenshots Needed

### Screenshot of User-Laptop Pinging Montreal Laptop

<img width="1384" height="702" alt="{BF8C43B2-4D1B-43C7-BCFF-95C77074B308}" src="https://github.com/user-attachments/assets/8e6130fc-71d3-4344-a804-7344d2f05692" />

### `sh ip route` on BTV-Router

<img width="565" height="387" alt="{348F2CCA-3A5C-458E-92C5-1F07F5C27E42}" src="https://github.com/user-attachments/assets/96ebaee3-8086-4f83-ab45-0bd922d7b05b" />

### `sh ip route` on MTL-Router

<img width="583" height="291" alt="{25AD8D67-DB61-4AA0-925C-3DF31C41B55F}" src="https://github.com/user-attachments/assets/9d4dd69a-f668-43ac-8fcd-188d7940dee8" />
