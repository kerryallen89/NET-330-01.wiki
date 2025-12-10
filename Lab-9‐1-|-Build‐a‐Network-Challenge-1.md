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
### BTV-DIST-Multilayer Switch
````
enable
conf t 
hostname BTV-Dist-MultiLayerSwitch

# Enable routing
ip routing

# Create the BTVUser VLAN
vlan 5
name BTVUser

exit 

# Create the BTVDataCenter VLAN
vlan 6 
name BTVDataCenter

exit

# Create the GW VLAN
vlan 10
name GW

# Set the IP for the BTVUser VLAN
int vlan 5
ip address 172.16.5.1 255.255.255.0

# Set the IP for the BTVDataCenter VLAN
int vlan 6
ip address 172.16.6.1 255.255.255.0

# Set the IP for the GW VLAN
int vlan 10
ip address 172.16.10.2 255.255.255.0

# Set the BTV user network
int fa0/2
switchport mode access
switchport access vlan 5
no shutdown

# Set the BTV data center network
int fa0/6
switchport mode access
switchport access vlan 6
no shutdown

# Set the GW network
int fa0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 5
switchport trunk allowed vlan add 6
switchport trunk allowed vlan add 10
no shutdown

exit

# Configure OSPF for each of the directly connected networks
router ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.5.0 0.0.0.255 area 0
````