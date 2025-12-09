# Lab 11-1: Cisco Access-List Assignment

In this lab, we will be using the guided Packet Tracer Activity to practice using standard and extended named access lists.

Important Notes -

* NOTE: There is a Typo in the Activity File - PC5's IP starts with 192.168 (there is a typo that says 192.169...)
* Enable password is: `cisco`
* Skip Step 4 (VTY line)
* ISP network is 200.200.200.0/24

### Test Ping

Used to test connectivity between PCs, Switches, and Routers!

<img width="1102" height="751" alt="image" src="https://github.com/user-attachments/assets/0ee30869-db44-41fa-9033-8b13f25111a0" />

***
## Configuring Router 3

````
enable
# PASSWORD IS CISCO AS MENTIONED ABOVE
configure terminal
ip access-list standard STND-1
deny 192.168.11.0 0.0.0.255
permit any
exit
interface serial 0/0/0
ip access-group STND-1 in
exit
exit
copy run start
````
### PC5 and PC3 can no longer communicate

<img width="696" height="771" alt="image" src="https://github.com/user-attachments/assets/6122834a-9ab5-4546-9fda-b81bc64dc53b" />

## Configuring Router 2

````
enable
# PASSWORD IS CISCO AS MENTIONED ABOVE
configure terminal
ip access-list extended EXTEND-1
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
permit ip any any
exit
interface Serial0/0/0
ip access-group EXTEND-1 out
exit
exit
copy run start
````
### Blocking 192.168.10.0/24 network from reaching the Internet

<img width="573" height="616" alt="image" src="https://github.com/user-attachments/assets/15b93825-e3dd-4c21-932e-e80b60b67127" />

* I ran `ping 192.168.20.201` again because the first packet timed out, so just to make sure nothing was wrong, I did it again.

## BONUS STUFF 🙉

### Block ISP to File Server on R1

Config below for blocking ISP to File Server R1 - this config goes on R1

````
enable
configure terminal
ip access-list extended Bonus1
deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
exit
interface Serial0/2/0
ip access-group Bonus1 in
exit
exit
copy run start
````

### Ping to File Server from ISP through R1 FAILURE

<img width="650" height="236" alt="image" src="https://github.com/user-attachments/assets/af79343e-c45c-4b25-99d2-4908771b4c9d" />

**I renamed the hostname of my ISP to include my name + notepad with my name 😄**

### Preventing Telnet Access to Mail Server

Testing Mail Server Access From a PC initially:

<img width="421" height="60" alt="image" src="https://github.com/user-attachments/assets/c6656813-7e49-48a5-84d4-ae9cfaf62a23" />

**Config Below is needed to close access - This goes on R1**

````
enable
configure terminal
ip access-list extended Bonus2
permit tcp any host 192.168.20.200 eq 25
permit tcp any host 192.168.20.200 eq 110
permit tcp any host 192.168.20.200 eq 143
deny ip any host 192.168.20.200
exit
interface fa0/0
ip access-group Bonus2 in
exit
exit
copy run start
````

**After Closing Access to Mail Server**

<img width="536" height="124" alt="image" src="https://github.com/user-attachments/assets/86f10e49-8ec8-4a9c-a210-1f0b12a587ff" />




