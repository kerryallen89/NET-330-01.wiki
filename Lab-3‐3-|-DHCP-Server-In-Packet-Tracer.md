# Lab 3-3: DHCP Server In Packet Tracer

Remember how annoying it was to assign the IP addresses to all the clients in Packet Tracer in the last lab. In this lab, you will configure a DHCP Server in Packet Tracer to assign IP's to laptops and workstations.

## Part 01 - Configuring DHCP-01

To start the lab off, I went on with configuring my DHCP-01 server. I did this by going under the `Services` tab and then under DHCP, I turned on DHCP. Then, I added a pool for each of my VLANs, setting the default gateway, an address, and then the maximum number of users. For my management VLAN, I used the default server pool.

<img width="1820" height="593" alt="image" src="https://github.com/user-attachments/assets/89116e3a-e2d1-4667-8c7c-4fe4fac39230" />

With DHCP now configured, I added a PC to East-Core-Switch. I wired it to the interface FastEthernet0/4. I configured this PC to retrieve its IP through DHCP.

<img width="688" height="293" alt="image" src="https://github.com/user-attachments/assets/e877fe5c-fb2a-44dc-a43a-ae8e54552aa9" />

## Part 02 - Configuring the East-Core-Switch

For this part, I went to the CLI inside the East-Core-Switch. Below are the following commands I used to set up IP helpers, which are used to forward DHCP broadcasts to my other PCs.

````
# Elevate the console
enable

# enter the configuration terminal
configure terminal

# Select the VLAN interfaces 100-140, and then give it an IP helper address that points towards DHCP-01
int vlan 100
ip helper-address 10.5.10.2

int vlan 110
ip helper-address 10.5.10.2

int vlan 120
ip helper-address 10.5.10.2

int vlan 130
ip helper-address 10.5.10.2

int vlan 140
ip helper-address 10.5.10.2
````

## Part 03 - Setting PCs to Retrieve DHCP IP Addresses

Finally, I went to each of my PCs and configured their network configuration to retrieve their IPs through DHCP. As you can see, they successfully received their new IP assignments.

<img width="684" height="288" alt="image" src="https://github.com/user-attachments/assets/1d3aaa5a-d0ef-495d-bf71-b4f67d58f8a2" />

After, I pinged various systems to ensure there was still connectivity in the network.

<img width="1241" height="832" alt="image" src="https://github.com/user-attachments/assets/89766a0d-80ea-4064-bd27-0c6d29d00cfc" />
