# Lab 6-3: NAT LAB 3 - Champlain Example Lab

In this lab, we will be using Champlain and the CNCS labs as an example for implementing NAT.

## Part 01 - Configuring the End Devices

I am going to configure each end device with an IP address, subnet mask, and default gateway. This was done by using the graciously provided subnet info in the Packet Tracer file:

<img width="177" height="136" alt="image" src="https://github.com/user-attachments/assets/f733845b-80b4-4ef8-830a-2a4a23877de5" />

## Part 02 - Setting up PAT on CC Border Router

In order to set up Port Access Translation (PAT) on the CC Border Router, I ran the following commands:

````
enable
configuration terminal

# This will permit the Foster network -> (192.168.3.0/24)
access-list 1 permit 192.168.3.0 0.0.0.255

# This will permit the Skiff network -> (192.168.1.0/24)
access-list 1 permit 192.168.1.0 0.0.0.255

# Used to define FastEthernet0/0 (192.168.100.1) as the inside interface
interface FastEthernet0/0
ip nat inside

# Defines FastEthernet0/1 (219.93.144.1) as the outside interface
interface FastEthernet0/1
ip nat outside

# Used to configure NAT overload (PAT) using the public IP on FastEthernet0/1
ip nat inside source list 1 interface FastEthernet0/1 overload
````
With port address translation set up, I wanted to make sure it was functional. This is done by first pinging the Burlington Telecom Server from the Skiff and Foster PCs.

<img width="423" height="189" alt="image" src="https://github.com/user-attachments/assets/9dde9212-c85d-40ef-9400-d470b40bb51d" />

## Part 03 - Configuring Static NAT

Now, I need to set up a static NAT, which is used to map the private IP of the Ireland Pub Web Server to a public IP. This can be done by running the command below:

````
ip nat inside source static 192.168.7.2 219.93.144.2
````

> What is being static NAT mapped -> Map private IP 192.168.7.2 to public IP 219.93.144.2

<img width="957" height="880" alt="image" src="https://github.com/user-attachments/assets/237103d6-cc54-494a-976f-a6e5d5e43b72" />

I then ran the following command to view the NAT mappings:

````
show ip nat translations
````

This is what was shown in the NAT map on the CC Border Router!

<img width="582" height="195" alt="image" src="https://github.com/user-attachments/assets/2c968801-e5d1-43cc-a553-9cd9d87c72e0" />

