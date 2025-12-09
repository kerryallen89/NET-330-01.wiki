# Lab 13-1: IPSEC Packet Tracer Class Lab

IPSEC Site-to-Site Lab

**Configure Interfaces**
* Assign appropriate IP addresses to all router interfaces and the servers
  * make sure to make a note of the addresses as you will need to keep track of them
* Assign default routes on Champlain and Middlebury Routers to point to VTEL
  * Hint: ip route 0.0.0.0 0.0.0.0 ...
* You should be able to ping from Champlain router to Middlebury router on Public IP's.
  * Do not proceed until public ping is successful
  * Champlain to Middlebury private ip's should not be able to ping

## Configs of Routers Required

Below are the configs required to set up the routers!

### Champlain Router
````
enable
configure terminal
interface fa0/0
ip address 216.93.144.2 255.255.255.0
no shutdown 
interface fa0/1
ip address 172.16.84.1 255.255.255.0
no shutdown
exit 
ip route 0.0.0.0 0.0.0.0 216.93.144.1
exit
copy run start
````
### Middlebury Router
````
enable
configure terminal
interface fa0/0
ip address 140.230.18.2 255.255.255.0
no shutdown
interface fa0/1
ip address 192.168.25.1 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 140.230.18.1
exit
copy run start
````
### VTEL Router
````
enable
configure terminal
interface fa0/0
ip address 216.93.144.1 255.255.255.0
no shutdown
interface fa0/1
ip address 140.230.18.1 255.255.255.0
no shutdown
exit
exit
copy run start
````
## Config of End Devices Required

### Champlain Server

<img width="700" height="271" alt="image" src="https://github.com/user-attachments/assets/d265c5df-895a-45e7-848a-e7cce4a73834" />

### Middlebury Server

<img width="696" height="273" alt="image" src="https://github.com/user-attachments/assets/55855f1e-4c83-4d6a-8651-56f2e14613f7" />

>**NOTE: BEFORE MOVING ON TO NEXT STEP! Please make sure that the Champlain Router and the Middlebury Router can ping each other! Private IPs shouldn't be able to (those on the Servers)**

<img width="637" height="105" alt="image" src="https://github.com/user-attachments/assets/6266fd93-abaa-482d-a796-fe09e272936f" />

## IKE Configurations

### Champlain Router
````
enable
configure terminal
access-list 110 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255

# Below, these commands are for encryption, pre-shared authentication, and DH group 5
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit

crypto isakmp key NET330 address 140.230.18.2
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
description VPN Connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 110
exit
interface fa0/0
crypto map VPN-MAP
exit
exit
copy run start
````
**Screenshot of running `crypto map VPN-MAP` and what it should print:**

<img width="452" height="44" alt="image" src="https://github.com/user-attachments/assets/2ec09235-87d9-4da1-bb46-22f8f2232897" />

### Middlebury Router
````
enable
configure terminal
access-list 110 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255

# Below, these commands are for encryption, pre-shared authentication, and DH group 5
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit

crypto isakmp key NET330 address 216.93.144.2
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Champlain
set peer 216.93.144.2
set transform-set VPN-SET
match address 110
exit
interface fa0/0
crypto map VPN-MAP
exit
exit
copy run start
````
**Screenshot of running `crypto map VPN-MAP` and what it should print:**

<img width="448" height="43" alt="image" src="https://github.com/user-attachments/assets/f76c925b-758c-4361-ad67-e78f5e0333cf" />

## Running `Show Crypto Ipsec sa` On Each Router

> In order to generate IPSEC information, I had to ping both routers again

### Champlain Router

<img width="700" height="614" alt="image" src="https://github.com/user-attachments/assets/1e25eef8-9212-4bc5-8638-71c3c4fdf10c" />

### Middlebury Router

<img width="700" height="615" alt="image" src="https://github.com/user-attachments/assets/4e5801c4-1e9f-4748-95fa-fbff70e82d1c" />

## Successful Pings Between Both Servers After IPSEC Setup

<img width="1247" height="810" alt="image" src="https://github.com/user-attachments/assets/e4b8b8c5-7a1b-4562-aef9-48337c27ccf7" />



