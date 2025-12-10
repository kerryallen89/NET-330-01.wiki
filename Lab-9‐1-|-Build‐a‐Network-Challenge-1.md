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
hostname MTL-Router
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

## Screenshots

### Screenshot of  "sh ip route" on BTV-Router

<img width="571" height="345" alt="image" src="https://github.com/user-attachments/assets/2cbabc84-1877-4967-81fc-9d0c1bf4822b" />

### Screenshot of "sh ip route" on MTL-Router

<img width="573" height="292" alt="image" src="https://github.com/user-attachments/assets/f769c5a4-710b-406e-887d-90bdcad8b817" />

### Screenshot of User Laptop pinging Montreal Laptop

<img width="1248" height="607" alt="image" src="https://github.com/user-attachments/assets/eaa27f0d-01dc-4703-8e59-2bbee7d62095" />
