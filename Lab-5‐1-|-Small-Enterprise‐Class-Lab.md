# Lab 5.1: Small Enterprise-Class Lab

For this lab - you will design and build a small enterprise network (in Packet Tracer) for a community healthcare facility.

## Part 01 - Lab Prep

* Open Packet Tracer and go to - Options - Preferences - Miscellaneous
* Set Auto File Backup Interval to 1 minute
* Save your workspace as NET-330-Lab-5-1-name
  * You need to save the file before auto backup starts working

<img width="489" height="240" alt="image" src="https://github.com/user-attachments/assets/694a6e00-e746-4eff-a0e8-d31fea517bc8" />

To start the auto file backups, I had gone ahead and saved the Packet Tracer file.

## Part 02 - Subnet Table

For a deliverable, we had to set up a VLAN table. This consisted of the names of the VLANs, their IDs, network addresses w/ subnet masks, default gateways, host ranges, and DHCP pool ranges for each of the VLANs needed.

<img width="737" height="237" alt="image" src="https://github.com/user-attachments/assets/8de379d4-8ee3-4a5c-9138-64838be7e869" />

## Part 03 - Setting up the infrastructure

For our infrastructure, we needed to create a single-distributed area. So I started off by creating three sections: border, core, and edge. In my border area, I put a 3560-24PS multilayer switch in my Border, then named it `Hospital Router`. Then, I put three 2960-24TT switches named `North Core`, `South Core`, and `Data Center Core` inside the Core. I then attached two Server-PTs to the `Data Center Core`, naming them `DNS Server` and `DHCP Server`. After, I used copper-cross-over wires and wired each of the core switches to the `Hospital Router`, and the edge switches to their respective core switches. Finally, using copper-straight-through, I connected each of the servers to the `Data Center Core`. Here is the completed infrastructure for Deliverable 2!

<img width="980" height="661" alt="image" src="https://github.com/user-attachments/assets/7e6e1cb0-d1dc-48f9-9807-420c4c5ed1f1" />

## Part 04 - Configuring the Hospital Router

Below is the needed configuration for the Hospital Router!

````
enable 
configure terminal
hostname Hospital-Router
ip routing 

interface vlan 1
ip address 10.10.0.1 255.255.255.0
exit

vlan 100
name Clinic
exit
interface vlan 100
ip address 10.10.1.1 255.255.254.0
exit

vlan 110
name Visitor
exit
interface vlan 110
ip address 10.10.3.1 255.255.254.0
exit

vlan 120
name Office
exit
interface vlan 120
ip address 10.10.5.1 255.255.254.0
exit

vlan 130
name Counseling
exit
interface vlan 130
ip address 10.10.7.1 255.255.255.0

exit

interface range FastEthernet0/1-3
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 130
exit
````

## Part 05 - Configuring the North Core Switch

Below is the needed configuration for the North Core Switch!

````
enable
configure terminal 
hostname North-Core

vlan 100
name Clinic

vlan 110 
name Visitor

vlan 120
name Office

vlan 130
name Counseling

exit 

interface vlan 1
ip address 10.10.0.1 255.255.255.0
exit

interface vlan 100
ip address 10.10.1.1 255.255.254.0
exit

interface vlan 110
ip address 10.10.3.1 255.255.254.0

interface vlan 120
ip address 10.10.5.1 255.255.254.0
exit

interface vlan 130
ip address 10.10.7.1 255.255.255.0
exit

interface range FastEthernet0/1-3
switchport mode trunk
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 120
switchport trunk allowed vlan add 130
exit