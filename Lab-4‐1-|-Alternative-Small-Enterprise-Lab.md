# Lab 4.1 | Alternative Small Enterprise Lab

### VLAN Assignments Used:

<img width="658" height="347" alt="image" src="https://github.com/user-attachments/assets/e176bf38-ba44-45e9-915f-8c68a247bdda" />

### Final Packet Tracer Infrastructure:

This is what the competed infrastructure looked like when everything was able to work!

<img width="602" height="468" alt="image" src="https://github.com/user-attachments/assets/0a960b52-43d9-4391-9f78-7ccca7b4b858" />

## Configurations:

### 1. WEST-MLS CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname West-MLS
West-MLS(config)#ip routing
West-MLS(config)#vlan 100
West-MLS(config-vlan)#name West-Clinic
West-MLS(config-vlan)#exit
West-MLS(config)#vlan 110
West-MLS(config-vlan)#name West-Admin
West-MLS(config-vlan)#exit
West-MLS(config)#interface vlan 100
West-MLS(config-if)#
%LINK-5-CHANGED: Interface Vlan100, changed state to up
ip address 192.168.10.1 255.255.255.0
West-MLS(config-if)#no shutdown
West-MLS(config-if)#exit
West-MLS(config)#interface vlan 110
West-MLS(config-if)#
%LINK-5-CHANGED: Interface Vlan110, changed state to up
ip address 192.168.11.1 255.255.255.0
West-MLS(config-if)#no shutdown
West-MLS(config-if)#exit
West-MLS(config)#interface range GigabitEthernet0/1-2
West-MLS(config-if-range)#switchport trunk encapsulation dot1q
West-MLS(config-if-range)#switchport mode trunk
West-MLS(config-if-range)#no shutdown
West-MLS(config-if-range)#exit
West-MLS(config)#end
copy running-config startup-config
````
### 2. CENTRAL-MLS CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname Central-MLS
Central-MLS(config)#ip routing
Central-MLS(config)#vlan 200
Central-MLS(config-vlan)#name Central-Clinic
Central-MLS(config-vlan)#exit
Central-MLS(config)#vlan 210
Central-MLS(config-vlan)#name Central-Admin
Central-MLS(config-vlan)#exit
Central-MLS(config)#interface vlan 200
Central-MLS(config-if)#
%LINK-5-CHANGED: Interface Vlan200, changed state to up
ip address 192.168.20.1 255.255.255.0
Central-MLS(config-if)#no shutdown
Central-MLS(config-if)#exit
Central-MLS(config)#vlvinterface vlan 210
Central-MLS(config-if)#
%LINK-5-CHANGED: Interface Vlan210, changed state to up
upuip address 192.168.21.1 255.255.255.0
Central-MLS(config-if)#no shutdown
Central-MLS(config-if)#exit
Central-MLS(config)#interface range GigabitEthernet0/1-2
Central-MLS(config-if-range)#switchport trunk encapsulation dot1q
Central-MLS(config-if-range)#switchport mode trunk
Central-MLS(config-if-range)#no shutdown
Central-MLS(config-if-range)#exit
Central-MLS(config)#end
copy running-config startup-config
````
### 3. EAST-MLS CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname East-MLS
East-MLS(config)#ip routing
East-MLS(config)#vlan 300
East-MLS(config-vlan)#name East-Clinic
East-MLS(config-vlan)#exit
East-MLS(config)#vlan 310
East-MLS(config-vlan)#name East-Admin
East-MLS(config-vlan)#exit
East-MLS(config)#interface vlan 300
East-MLS(config-if)#
%LINK-5-CHANGED: Interface Vlan300, changed state to up
uiuip address 192.168.30.1 255.255.255.0
East-MLS(config-if)#no shutdown
East-MLS(config-if)#exit
East-MLS(config)#interface vlan 310
East-MLS(config-if)#
%LINK-5-CHANGED: Interface Vlan310, changed state to up
ip address 192.168.31.1 255.255.255.0
East-MLS(config-if)#no shutdown
East-MLS(config-if)#exit
East-MLS(config)#interface range GigabitEthernet0/1-2
East-MLS(config-if-range)#switchport trunk encapsulation dot1q
East-MLS(config-if-range)#switchport mode trunk
East-MLS(config-if-range)#no shutdown
East-MLS(config-if-range)#exit
East-MLS(config)#end
copy running-config startup-config
````
### 4. NORTH-WEST-WING-SW CONFIGURATION
````
Switch>enable
Switch#configure terminal
Switch(config)#hostname North-West-Wing-SW
North-West-Wing-SW(config)#vlan 100
North-West-Wing-SW(config-vlan)#name West-Clinic
North-West-Wing-SW(config-vlan)#exit
North-West-Wing-SW(config)#vlan 110
North-West-Wing-SW(config-vlan)#name West-Admin
North-West-Wing-SW(config-vlan)#exit
North-West-Wing-SW(config)#interface GigabitEthernet0/1
North-West-Wing-SW(config-if)#switchport mode trunk
North-West-Wing-SW(config-if)#no shutdown
North-West-Wing-SW(config-if)#exit
North-West-Wing-SW(config)#interface FastEthernet0/1
North-West-Wing-SW(config-if)#switchport mode access
North-West-Wing-SW(config-if)#switchport access vlan 100
North-West-Wing-SW(config-if)#no shutdown
North-West-Wing-SW(config-if)#exit
North-West-Wing-SW(config)#end 
copy running-config startup-config
````
### 5. SOUTH-WEST-WING-SW CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname South-West-Wing-SW
South-West-Wing-SW(config)#vlan 100
South-West-Wing-SW(config-vlan)#name West-Clinic
South-West-Wing-SW(config-vlan)#exit
South-West-Wing-SW(config)#vlan 110
South-West-Wing-SW(config-vlan)#name West-Admin
South-West-Wing-SW(config-vlan)#exit
South-West-Wing-SW(config)#interface GigabitEthernet0/2
South-West-Wing-SW(config-if)#switchport mode trunk
South-West-Wing-SW(config-if)#no shutdown
South-West-Wing-SW(config-if)#exit
South-West-Wing-SW(config)#interface FastEthernet0/1
South-West-Wing-SW(config-if)#switchport mode access
South-West-Wing-SW(config-if)#switchport access vlan 110
South-West-Wing-SW(config-if)#no shutdown
South-West-Wing-SW(config-if)#exit
South-West-Wing-SW(config)#end
copy running-config startup-config
````
### 6. NORTH-CENTRAL-WING-SW CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname North-Central-Wing-SW
North-Central-Wing-SW(config)#vlan 200
North-Central-Wing-SW(config-vlan)#name Central-Clinic
North-Central-Wing-SW(config-vlan)#exit
North-Central-Wing-SW(config)#vlan 210
North-Central-Wing-SW(config-vlan)#name Central-Admin
North-Central-Wing-SW(config-vlan)#exit
North-Central-Wing-SW(config)#interface GigabitEthernet 0/1
North-Central-Wing-SW(config-if)#switchport mode trunk
North-Central-Wing-SW(config-if)#no shutdown
North-Central-Wing-SW(config-if)#exit
North-Central-Wing-SW(config)#interface FastEthernet0/1
North-Central-Wing-SW(config-if)#switchport mode access
North-Central-Wing-SW(config-if)#switchport access vlan 200
North-Central-Wing-SW(config-if)#no shutdown
North-Central-Wing-SW(config-if)#exit
North-Central-Wing-SW(config)#end
copy running-config startup-config
````
### 7. SOUTH-CENTRAL-WING-SW CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname South-Central-Wing-SW
South-Central-Wing-SW(config)#vlan 200
South-Central-Wing-SW(config-vlan)#name Central-Clinic
South-Central-Wing-SW(config-vlan)#exit
South-Central-Wing-SW(config)#vlan 210
South-Central-Wing-SW(config-vlan)#name Central-Admin
South-Central-Wing-SW(config-vlan)#exit
South-Central-Wing-SW(config)#interface GigabitEthernet 0/1
South-Central-Wing-SW(config-if)#switchport mode trunk
South-Central-Wing-SW(config-if)#no shutdown
South-Central-Wing-SW(config-if)#exit
South-Central-Wing-SW(config)#interface FastEthernet0/1
South-Central-Wing-SW(config-if)#switchport mode access
South-Central-Wing-SW(config-if)#switchport access vlan 210
South-Central-Wing-SW(config-if)#no shutdown
South-Central-Wing-SW(config-if)#exit
South-Central-Wing-SW(config)#end
````
### 8. NORTH-EAST-WING-SW CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname North-East-Wing-SW
North-East-Wing-SW(config)#vlan 300
North-East-Wing-SW(config-vlan)#name East-Clinic
North-East-Wing-SW(config-vlan)#exit
North-East-Wing-SW(config)#vlan 310
North-East-Wing-SW(config-vlan)#name East-Admin
North-East-Wing-SW(config-vlan)#exit
North-East-Wing-SW(config)#interface GigabitEthernet 0/1
North-East-Wing-SW(config-if)#switchport mode trunk
North-East-Wing-SW(config-if)#no shutdown
North-East-Wing-SW(config-if)#exit
North-East-Wing-SW(config)#interface FastEthernet0/1
North-East-Wing-SW(config-if)#switchport mode access
North-East-Wing-SW(config-if)#switchport access vlan 300
North-East-Wing-SW(config-if)#no shutdown
North-East-Wing-SW(config-if)#exit
North-East-Wing-SW(config)#end
copy running-config startup-config
````
### 9. SOUTH-EAST-WING-SW CONFIGURATION
````
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname South-East-Wing-SW
South-East-Wing-SW(config)#vlan 300
South-East-Wing-SW(config-vlan)#name East-Clinic
South-East-Wing-SW(config-vlan)#exit
South-East-Wing-SW(config)#vlan 310
South-East-Wing-SW(config-vlan)#name East-Admin
South-East-Wing-SW(config-vlan)#exit
South-East-Wing-SW(config)#interface GigabitEthernet 0/2
South-East-Wing-SW(config-if)#switchport mode trunk
South-East-Wing-SW(config-if)#no shutdown
South-East-Wing-SW(config-if)#exit
South-East-Wing-SW(config)#interface FastEthernet 0/1 
South-East-Wing-SW(config-if)#switchport mode access
South-East-Wing-SW(config-if)#switchport access vlan 310
South-East-Wing-SW(config-if)#no shutdown
South-East-Wing-SW(config-if)#exit
South-East-Wing-SW(config)#end
copy running-config startup-config
````
## PC CONFIGURATIONS

* West-Clinic PC (connected to North-West-Wing-SW): 
  * IP Address - 192.168.10.10 
  * Subnet Mask - 255.255.255.0 
  * Default Gateway - 192.168.10.1

* West-Admin PC (connected to South-West-Wing-SW): 
  * IP Address - 192.168.11.10 
  * Subnet Mask - 255.255.255.0 
  * Default Gateway - 192.168.11.1

* Central-Clinic PC (connected to North-Central-Wing-SW): 
  * IP Address - 192.168.20.10 
  * Subnet Mask - 255.255.255.0 
  * Default Gateway - 192.168.20.1

* Central-Admin PC (connected to South-Central-Wing-SW): 
  * IP Address - 192.168.21.10 
  * Subnet Mask - 255.255.255.0 
  * Default Gateway - 192.168.21.1

* East-Clinic PC (connected to North-East-Wing-SW): 
  * IP Address - 192.168.30.10 
  * Subnet Mask - 255.255.255.0 
  * Default Gateway - 192.168.30.1

* East-Admin PC (connected to South-East-Wing-SW): 
  * IP Address - 192.168.31.10 
  * Subnet Mask - 255.255.255.0 
  * Default Gateway - 192.168.31.1