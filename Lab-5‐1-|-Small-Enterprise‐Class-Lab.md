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

<img width="740" height="241" alt="image" src="https://github.com/user-attachments/assets/1e8adaec-e99b-4533-a5b5-18aa3007c4ff" />

## Part 03 - Setting up the infrastructure

For our infrastructure, we needed to create a single-distributed area. So I started off by creating three sections: border, core, and edge. In my border area, I put a 3560-24PS multilayer switch in my Border, then named it `Hospital Router`. Then, I put three 2960-24TT switches named `North Core`, `South Core`, and `Data Center Core` inside the Core. I then attached two Server-PTs to the `Data Center Core`, naming them `DNS Server` and `DHCP Server`. After, I used copper-cross-over wires and wired each of the core switches to the `Hospital Router`, and the edge switches to their respective core switches. Finally, using copper-cross-over wires, I connected each of the servers to the `Data Center Core`. Here is the completed infrastructure for Deliverable 2!

<img width="940" height="637" alt="image" src="https://github.com/user-attachments/assets/8c80bddd-f140-4555-b133-03fcb81647ad" />

## Part 04 - Configuring the Hospital Router

Below is the needed configuration for the Hospital Router!

````
enable 
configure terminal
hostname Hospital-Router
ip routing 

interface vlan 1
ip address 10.26.6.1 255.255.255.0
exit

vlan 100
name Clinic
exit
interface vlan 100
ip address 10.26.0.1 255.255.254.0
exit

vlan 200
name Visitor
exit
interface vlan 200
ip address 10.26.2.1 255.255.254.0
exit

vlan 300
name Office
exit
interface vlan 300
ip address 10.26.4.1 255.255.254.0
exit

vlan 400
name Counseling
exit
interface vlan 400
ip address 10.26.7.1 255.255.255.0

exit

interface range FastEthernet0/1-3
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 400
exit
````
## Screenshot of PC with DHCP

<img width="695" height="295" alt="image" src="https://github.com/user-attachments/assets/5a793226-f531-44fd-a1f2-361037080251" />


## Screenshot of PCs pinging

## DNS Resolution