# Lab 2-1: Subnet Design

Class lab to Design Network for a School and Build in Packet Tracer.

For this lab, your assigned network is:

10.x.0.0/16 where x is the number of the day you were born. (e.g. 10.5.0.0/16)

## Part 01 - Design Addressing

Below is a VLAN table I created for this lab:

<img width="965" height="267" alt="image" src="https://github.com/user-attachments/assets/3a68384f-c9a0-4f58-99ac-1a53b9f889ed" />

### Start Building Network in Packet Tracer

The lab was completed using this Packet Tracer file [here](https://champlain.instructure.com/courses/2477302/files/365941981/download?wrap=1)

## Part 02 - Edge Configuration => Use the Following Guidelines:

**Configure Edge Switches**

* Add vlans to the vlan database
  * 100 and 110 to all
  * 130 (Lab1) in East-02 switch only
  * 140 (Lab2) in West-02 switch only

* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

I began by configuring each of the edge switches. Here I used the following commands to create the appropriate VLANs for each edge switch:

````
# Elevate terminal
enable 

# Enter the configuration terminal
configure terminal

# Create a VLAN with the database value of 100
vlan 100

# Name the VLAN to 'FacStaff'
name FacStaff

# Create a VLAN with the database value of 110
vlan 110

# Name the VLAN to 'Student'
name Student

# East-02 switch ONLY - Create a VLAN with a database value of 130
vlan 130

# East-02 switch ONLY - Name the VLAN to 'Lab1'
name Lab1

# West-02 switch ONLY - Create a VLAN with a database value of 140
vlan 140

# West-02 switch ONLY - Name the VLAN to 'Lab2'
name Lab2
````
From here, I configured the interfaces to use the appropriate VLANs. I did this by running the following commands:
````
# Exit vlan configuration
exit

# Configure the ports 4-12
interface range FastEthernet 0/4-12

# Set each of these interfaces to set the switch port mode to access, and use the VLAN 100 (FacStaff)
switchport access vlan 100

# Exit out of the interface configuration
exit 

# Configure the ports 13-20
interface range FastEthernet 0/13-20

# Set each of these interfaces to set the switch port mode to access, and use the VLAN 110 (Student)
switchport access vlan 110

# Exit out of the interface configuration
exit 

# East-Edge-02 switch ONLY - Configure the ports 21-24
interface range FastEthernet 0/21-24

# East-Edge-02 switch ONLY - Set each of these interfaces to set the switch port mode to access, and use the VLAN 130 (Lab1)
switchport access vlan 130

# West-Edge-02 switch ONLY - Configure the ports 21-24
interface range FastEthernet 0/21-24

# West-Edge-02 switch ONLY - Set each of these interfaces to set the switch port mode to access, and use the VLAN 140 (Lab2)
switchport access vlan 140

# Exit out of the configuration terminal
exit
````
## Part 03 - Configure End User Devices

I configured each of my FacStaff PCs. The default gateway is 10.5.11.1, a /24 subnet mask of 255.255.255.0, and a valid IP underneath that network (10.5.11.2-7):

<img width="699" height="289" alt="image" src="https://github.com/user-attachments/assets/a648ce04-a888-4346-99a2-75a5b56e01ed" />

Then, I configured each of the Student PCs. I gave each of these a default gateway of 10.5.8.1, a /23 subnet mask of 255.255.254.0, and a valid IP address underneath that network (10.5.8.2-7):

<img width="698" height="286" alt="image" src="https://github.com/user-attachments/assets/27c766de-a1e4-4c4b-a39d-75b62ae573a8" />

After, I configured each of the Lab1 PCs. I gave each of these a default gateway of 10.5.12.1, a /26 subnet mask of 255.255.255.192, and a valid IP address underneath that network (10.5.12.2-3):

<img width="704" height="294" alt="image" src="https://github.com/user-attachments/assets/d3be1916-2515-4714-81d6-79b4a9e6301d" />

I then configured the Lab2 PC. I gave it a default gateway of 10.5.12.65, a /26 subnet mask of 255.255.255.192, and a valid IP address underneath that network (10.5.12.66):

<img width="693" height="297" alt="image" src="https://github.com/user-attachments/assets/9f79c659-90a9-4ef3-92d5-ecae8e17c9b2" />

## Part 04 - Cabling the edge switches

I started off cabling the FacStaff PCs. Use copper straight-through cables, then cable FastEthernet0 on each PC to its respective switch on the correct interface for the VLAN that is configured for that group (FastEthernet0/4-5). Continue this to complete cabling the rest of the Student PCs on interfaces FastEthernet0/13-14, and Lab1/Lab2 PCs on interfaces FastEthernet0/21-24:

<img width="1245" height="572" alt="image" src="https://github.com/user-attachments/assets/509d8d71-f273-4cd5-bc12-b212628ee8fb" />

With each of my PCs cabled, I tested that they had been configured properly. I pinged across on and across VLANs to ensure that each of the VMs on the same VLAN should be able to communicate, but not those on different VLANs: 

<img width="1229" height="792" alt="image" src="https://github.com/user-attachments/assets/f9c10e5f-8037-43d3-a984-e2193d42534f" />

## Part 05 - Configure Switches For Trunking

To configure each of the core switches, I ran the following commands in CLI:

````
# Elevate the terminal
enable

# Enter the configuration terminal
configure terminal

# Create a VLAN with the database value of 100
vlan 100

# Name the VLAN to 'FacStaff'
name FacStaff

# Create a VLAN with the database value of 110
vlan 110

# Name the VLAN to 'Student'
name Student

# Create a VLAN with a database value of 130
vlan 130

# Name the VLAN to 'Lab1'
name Lab1

# Create a VLAN with a database value of 140
vlan 140

# Name the VLAN to 'Lab2'
name Lab2

# Exit VLAN configuration
exit

# Configure interfaces FastEthernet 0/1-2
interface range FastEthernet 0/1-2

# Set the switchport mode to trunk and the encapsulation method to dot1q
switchport trunk encapsulation dot1q
switchport mode trunk

# Set trunk access for the newly created VLANs (100, 110, 130, 140)
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 130
switchport trunk allowed vlan add 140
````
Moving on, I configured each of the edge switches' FastEthernet 0/1-2 interfaces to allow for trunking for the newly created VLANs. I did this with the following commands:
````
# Elevate CLI
enable

# Enter the configuration terminal
configure terminal

# Configure interfaces FastEthernet 0/1-2
interface range FastEthernet 0/1-2

# Set the switchport mode to trunk
switchport mode trunk

# Set trunk access for the newly created VLANs (100, 110, 130, 140)
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
# East-Edge-02 ONLY
switchport trunk allowed vlan add 130
# West-Edge-02 ONLY
switchport trunk allowed vlan add 140
````
## Part 06 - Cabling the Core Switches

To cable the Core Switches, I selected the copper cross-over cable, then cabled FastEthernet 0/1 on each edge switch to FastEthernet 0/1-2 on the core switches.

<img width="1299" height="522" alt="image" src="https://github.com/user-attachments/assets/f961c410-c618-44dc-adb8-b5e0d92cc98a" />

Then I verified that each PC on a VLAN could ping a PC on the same VLAN on a different switch:

<img width="429" height="109" alt="image" src="https://github.com/user-attachments/assets/bdec8f0c-3cbc-45c0-b8ff-66f783b73f05" />

## Part 07 - Enable Routing

Now on to setting up routing, Go to the command line on the East-Core-Switch, then run the following commands to enable IP routing, and configure each VLAN with an IP:

````
# Elevate CLI
enable

# Enter the configuration terminal
configure terminal

# Enable routing
ip routing

# Configure VLAN 100 (FacStaff)
interface vlan 100
ip address 10.5.11.1 255.255.255.0 

# Configure VLAN 110 (Student)
interface vlan 110
ip address 10.5.8.1 255.255.254.0 

# Configure VLAN 130 (Lab1)
interface vlan 130
ip address 10.5.12.1 255.255.255.192

# Configure VLAN 140 (Lab2)
interface vlan 140
ip address 10.5.12.65 255.255.255.192
````

## Part 08 - Configure East-West Trunk

Now we need to configure each core switch so that they can communicate with each other. This is done by running the following commands:

````
# Elevate CLI
enable

# Enter the configuration terminal
configure terminal

# Select the GigabitEthernet 0/1 interface
interface GigabitEthernet 0/1

# Set the switchport mode to trunk and the encapsulation method to dot1q
switchport trunk encapsulation dot1q
switchport mode trunk

# Set trunk access for the newly created VLANs (100, 110, 130, 140)
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 110
switchport trunk allowed vlan add 130
switchport trunk allowed vlan add 140
````

I then cabled the core switches together with copper straight-through cables on the GigabitEthernet 0/1 interface. I then pinged across the network to ensure that PCs could ping other PCs on the other end of the network as shown below!

<img width="1266" height="527" alt="image" src="https://github.com/user-attachments/assets/a00c9c69-44b1-4972-8209-fc5e65a95174" />

<img width="687" height="82" alt="image" src="https://github.com/user-attachments/assets/0e79110d-e478-459e-8b06-2b18429d0c71" />

I saved my switch configs by running this command:
````
copy running-config startup-config
````