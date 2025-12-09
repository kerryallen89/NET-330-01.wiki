# Lab 12-1: IPv6 PT Lab

For this lab, we will be working with IPv6 between 2 Sites.

Guidelines:

2620:E4:C000::/64 assigned prefix to Champlain College
2001:1890:139D::/64 assigned prefix to Middlebury College
1800:2200:185::/64 is the network used by the ISP, VTEL, to connect Champlain and Middlebury.

## Config for Champlain College Router (CC-R)

````
enable
configure terminal
ipv6 general-prefix cc-pre 2620:E4:C000::/64
interface fa0/1
ipv6 address 2620:E4:C000::1/64
no shutdown 
exit
ipv6 unicast-routing
exit
copy run start
````

**Turn on Auto Config for IPv6 on the Champlain Host, should look like this!**

<img width="692" height="451" alt="image" src="https://github.com/user-attachments/assets/36741634-7e80-4e9d-9dff-34b592027d78" />

## Config for Middlebury College Router (MC-R)
````
enable 
configure terminal
ipv6 general-prefix mbc-pre 2001:1890:139D::/64
interface fa0/1
ipv6 address 2001:1890:139D::/64
no shutdown
exit
ipv6 unicast-routing
exit
copy run start
````
**Turn on Auto Config for IPv6 on the Middlebury Host, should look like this!**

<img width="697" height="446" alt="image" src="https://github.com/user-attachments/assets/7dcd0840-250b-4e79-aa17-0c3230347ba7" />

## Config for VTEL Router
````
enable
configure terminal
ipv6 unicast-routing
interface fa0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
exit
do show ipv6 interface brief
exit
copy run start
````
> NOTE: Showing Ipv6 interfaces should look like this!

<img width="432" height="129" alt="image" src="https://github.com/user-attachments/assets/80545ff5-e1fb-44b8-b01c-2cdee56e82ff" />

## Setting Autoconfig for Routers

### Champlain College Router (CC-R)
````
enable
configure terminal
interface fa0/0
ipv6 address autoconfig
no shutdown
exit
do show ipv6 interface brief
exit
copy run start
````
> NOTE: Showing Ipv6 interfaces should look like this!

<img width="434" height="125" alt="image" src="https://github.com/user-attachments/assets/1e2dd74c-0bea-4635-87c5-ebec55316669" />

### Middlebury College Router (MC-R)
````
enable
configure terminal
interface fa0/0
ipv6 address autoconfig
no shutdown
exit
do show ipv6 interface brief
exit
copy run start
````
> NOTE: Showing Ipv6 interfaces should look like this!

<img width="396" height="126" alt="image" src="https://github.com/user-attachments/assets/980a607d-ce1e-4fde-8d05-2b2f42455347" />

## Setting Up RIP

### Champlain College Router (CC-R)
````
enable
configure terminal
interface fa0/0
ipv6 rip process1 enable
interface fa0/1
ipv6 rip process1 enable
exit
exit
copy run start
````
### Middlebury College Router (MC-R)
````
enable 
configure terminal
interface fa0/0
ipv6 rip process1 enable
interface fa0/1
ipv6 rip process1 enable
exit
exit
copy run start
````
### VTEL Router
````
enable 
configure terminal
interface fa0/0
ipv6 rip process1 enable
exit
exit
copy run start
````

## Screenshots 🐵

### Show IPv6 Route on all Three Routers

**Champlain College Router (CC-R)**

<img width="580" height="547" alt="image" src="https://github.com/user-attachments/assets/5152a667-093d-401c-95f7-7589a620a35b" />

**Middlebury College Router (MC-R)**

<img width="557" height="614" alt="image" src="https://github.com/user-attachments/assets/dca1a54a-df99-4bb7-8c7d-8ebf497023b7" />

**VTEL Router**

<img width="579" height="618" alt="image" src="https://github.com/user-attachments/assets/cae3df90-9ef2-444a-8ceb-92abc325ca39" />

### Successful Ping Between Champlain College and Middlebury College Hosts

<img width="947" height="821" alt="image" src="https://github.com/user-attachments/assets/644f5050-b3e5-4518-98e4-b50943f781ac" />

> NOTE: You can copy and paste the IPv6 address into the other host's console, saves time instead of typing it out manually!