# Lab 2-1: Subnet Design

Class lab to Design Network for a School and Build in Packet Tracer.

For this lab, your assigned network is:

10.x.0.0/16 where x is the number of the day you were born. (e.g. 10.5.0.0/16)

## 1. Design Addressing

Below is a VLAN table I created for this lab:

<img width="965" height="267" alt="image" src="https://github.com/user-attachments/assets/3a68384f-c9a0-4f58-99ac-1a53b9f889ed" />

## Start Building Network in Packet Tracer

The lab was completed using this Packet Tracer file [here](https://champlain.instructure.com/courses/2477302/files/365941981/download?wrap=1)

### Edge Configuration - use the following guidelines:

**Configure Edge Switches**

* Add vlans to the vlan database
  * 100 and 110 to all
  * 130 (Lab1) in East-02 switch only
  * 140 (Lab2) in West-02 switch only

* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24









