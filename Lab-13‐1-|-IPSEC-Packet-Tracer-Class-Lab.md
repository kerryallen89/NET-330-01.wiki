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