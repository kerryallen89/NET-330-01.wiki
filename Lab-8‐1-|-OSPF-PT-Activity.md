# Lab 8.1 - OSPF PT Activity

In this individual lab, you will configure OSPF for a small enterprise with 4 routers.

Use the following table for IP addressing of your devices and networks. X is the number of your birthdate.

### Table:

<img width="580" height="213" alt="image" src="https://github.com/user-attachments/assets/d5ef75e5-e186-4ccf-8940-019d709908b5" />

## Config:

### Datacenter Router

````
enable
configure terminal
hostname KerryA-DataCenter-Router3
interface GigabitEthernet0/0
ip address 10.5.1.22 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.5.1.33 255.255.255.252
no shutdown
interface GigabitEthernet0/2
ip address 10.5.1.2 255.255.255.248
no shutdown
exit
exit 
copy run start
````
### Border Router
````
enable 
configure terminal
hostname KerryA-Border-Router1
interface GigabitEthernet0/0
ip address 10.5.1.1 255.255.255.248
no shutdown
exit
exit
copy run start 
````
### East Router
````
enable
configure terminal
hostname KerryA-East-Router2
interface GigabitEthernet0/0
ip address 10.5.1.21 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.5.20.1 255.255.255.0
no shutdown
exit
exit
copy run start
````
### West Router
````
enable 
configure terminal
hostname KerryA-West-Router4
interface GigabitEthernet0/0
ip address 10.5.1.34 255.255.255.252
no shutdown
interface GigabitEthernet0/1
ip address 10.5.40.1 255.255.255.0
no shutdown
exit
exit
copy run start
````

### Proof It Works:

<img width="707" height="528" alt="image" src="https://github.com/user-attachments/assets/286cdcc6-4ec6-4eff-bf84-ef6a8fcc9843" />

## OSPF

Here I configured OSPF on all the routers!

### Datacenter Router
````
enable 
configure terminal
router ospf 1
network 10.5.1.0 0.0.0.7 area 0
network 10.5.1.20 0.0.0.3 area 0
network 10.5.1.32 0.0.0.3 area 0
exit
exit
copy run start
````
### Border Router
````
enable 
configure terminal
router ospf 1
network 10.5.1.0 0.0.0.7 area 0
exit
exit
copy run start
````
### East Router
````
enable
configure terminal
router ospf 1
network 10.5.1.20 0.0.0.3 area 0
network 10.5.20.0 0.0.0.255 area 0
exit
exit
copy run start
````
### West Router
````
enable
configure terminal
router ospf 1
network 10.5.1.32 0.0.0.3 area 0
network 10.5.40.0 0.0.0.255 area 0
exit
exit
copy run start
````
## Deliverables

* **Successful ping of East and West PC**

<img width="961" height="802" alt="image" src="https://github.com/user-attachments/assets/fc6081af-355d-41e5-9296-77b6ea73cd75" />

* **Output of "sh ip route" on Data Center Router (this should show that all the networks are in the table, with East and West acquired through OSPF)**

<img width="597" height="419" alt="image" src="https://github.com/user-attachments/assets/ca591158-c17d-4453-be66-ef3f94564bc6" />

* **Output of "sh ip route" on East Router**

<img width="700" height="712" alt="image" src="https://github.com/user-attachments/assets/2550d552-5ebb-4da5-a790-a2bfa790b08f" />

* **Output of "sh ip route" on West Router**

<img width="697" height="646" alt="image" src="https://github.com/user-attachments/assets/d29fa25b-eee9-49b1-827d-e0ee3a81c9fd" />
