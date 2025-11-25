# Lab 3-2: Lab Prep

For this week's lab - you need to use your completed Packet Tracer file from Week 2 lab, or use [this starter file.](https://champlain.instructure.com/courses/2477302/files/365941933/download?wrap=1)

## 

### Part 01 - Configuring DHCP-Server

I added a Server-PT to the left of the East Core Switch, naming it `DHCP-Server`. I then configured this server giving it an IP address of 10.5.10.2, a subnet of 255.255.255.0, and a default gateway of 10.5.10.1, using my IP schema that was required.

<img width="796" height="442" alt="image" src="https://github.com/user-attachments/assets/1ea565e5-e586-4d28-840d-a5e0bd851656" />

### Part 02 - Configuring the East-Core-Switch

I then set East-Core-Switch's FastEthernet0/3 as an access port on VLAN 1. This is done by running the following commands into its CLI:

````
# Elevate the terminal 
enable

# Enter the configuration terminal
configure terminal

# Select the FastEthernet0/3 interface
interface FastEthernet0/3

# Set interface FastEthernet0/3 as an access port on VLAN 1
switchport access vlan 1

# Exit out of the interface configuration
exit

# Select VLAN 1 and give it an IP address of 10.1.10.1 and a /24 subnet mask
interface vlan 1
ip address 10.5.10.1 255.255.255.0

# Enable the VLAN 1 interface
no shutdown
````
### Part 03 - Wiring DHCP-Server and testing

To complete the lab, we need to hook up the DHCP server to the rest of our network. So, I took a copper straight-through cable and wired the DHCP-Server to East-Core-Switch's FastEthernet0/3 port. After this, I then pinged from the DHCP-Server to the East-Core-Switch and a couple of other PCs on the network. 

<img width="1257" height="822" alt="image" src="https://github.com/user-attachments/assets/20c1bb69-33bd-4cf3-bd33-0d95cfb75245" />