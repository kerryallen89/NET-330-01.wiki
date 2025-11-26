# Lab 6-2: NAT Configuration - PAT (Port Address Translation)

In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

For this lab, we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

## Part 01 - Configure Router 1

Below are the configurations I did for Router 1, this is done with the following commands:

````
Router>enable
Router#configure terminal
Router(config)#hostname Router1
Router1(config)#interface FastEthernet0/0
Router1(config-if)#ip address 192.168.0.1 255.0.0.0
Router1(config-if)#no shutdown
Router1(config-if)#exit

Router1(config)#interface serial 0/0/0
Router1(config-if)#ip address 30.0.0.1 255.0.0.0
Router1(config-if)#no shutdown
Router1(config-if)#exit
````
## Part 02 - Configure Router 2

Below are the configurations I did for Router 2, this is done with the following commands:

````
Router>enable
Router#configure terminal
Router(config)#hostname Router2
Router2(config)#interface FastEthernet0/0
Router2(config-if)#ip address 20.0.0.1 255.0.0.0
Router2(config-if)#no shutdown
Router2(config-if)#exit

Router2(config)#interface serial 0/0/0
Router2(config-if)#ip address 30.0.0.2 255.0.0.0
Router2(config-if)#no shutdown
Router2(config-if)#exit
````

## Part 03 - Configure routing

I then configured the default routing by running the following command on Router 1:

````
# Configure the default routing
Router1(config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2
````

## Part 04 - Configure PAT on Router 1

Now I have to configure PAT or Port Address Translation onto Router 1. This is done by running the following commands:

````
Router1#configure terminal
Router1(config)#interface FastEthernet0/0
Router1(config-if)#ip nat inside
Router1(config-if)#exit
Router1(config)#interface serial 0/0/0
Router1(config-if)#ip nat outside
Router1(config-if)#exit

# Creates a static rule
Router1(config)#ip nat inside source static 10.0.0.2 50.0.0.1

# This will create a NAT pool named 'test' that 192.168 clients can connect to. In this case, the pool has only one IP (which is 30.0.0.120)
Router1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

# Creates an access list that defines which internal IPs are allowed to use the pool
Router1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
Router1(config)#ip nat inside source list 1 pool test overload
````
I then went to the web browser on PC0 and connected to the web server on 20.0.0.2, what should be shown is in the screenshot below:

<img width="698" height="294" alt="image" src="https://github.com/user-attachments/assets/d7de423a-c63f-4a08-81e4-f26bc9cbb438" />

Run the following command to view the NAT table:

````
# Show NAT table
Router1#show ip nat translations
````
<img width="559" height="379" alt="image" src="https://github.com/user-attachments/assets/cdd56c43-2875-4fa0-afa6-4fe2aa8d877c" />

