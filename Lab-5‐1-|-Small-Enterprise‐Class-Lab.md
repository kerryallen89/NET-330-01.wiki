# Lab 5.1: Small Enterprise-Class Lab

For this lab - you will design and build a small enterprise network (in Packet Tracer) for a community healthcare facility.

## Part 01 - Lab Prep

* Open Packet Tracer and go to - Options - Preferences - Miscellaneous
* Set Auto File Backup Interval to 1 minute
* Save your workspace as NET-330-Lab-5-1-name
  * You need to save the file before auto backup starts working

<img width="489" height="240" alt="image" src="https://github.com/user-attachments/assets/694a6e00-e746-4eff-a0e8-d31fea517bc8" />

To start the auto file backups, I had gone ahead and saved the Packet Tracer file.

## Part 02 - Subnet Table

For a deliverable, we had to set up a VLAN table. This consisted of the names of the VLANs, their IDs, network addresses w/ subnet masks, default gateways, host ranges, and DHCP pool ranges for each of the VLANs needed.

<img width="740" height="241" alt="image" src="https://github.com/user-attachments/assets/1e8adaec-e99b-4533-a5b5-18aa3007c4ff" />

## Part 03 - Setting up the infrastructure

For our infrastructure, we needed to create a single-distributed area. So I started off by creating three sections: border, core, and edge. In my border area, I put a 3560-24PS multilayer switch in my Border, then named it `Hospital Router`. Then, I put three 2960-24TT switches named `North Core`, `South Core`, and `Data Center Core` inside the Core. I then attached two Server-PTs to the `Data Center Core`, naming them `DNS Server` and `DHCP Server`. After, I used copper-cross-over wires and wired each of the core switches to the `Hospital Router`, and the edge switches to their respective core switches. Finally, using copper-cross-over wires, I connected each of the servers to the `Data Center Core`. Here is the completed infrastructure for Deliverable 2!

<img width="940" height="637" alt="image" src="https://github.com/user-attachments/assets/8c80bddd-f140-4555-b133-03fcb81647ad" />

## Deliverable - Screenshot of PC with DHCP

Here is the North Clinic PC with an address given by the DHCP server:

<img width="798" height="484" alt="image" src="https://github.com/user-attachments/assets/0ac08cfa-42ae-4ffd-badd-348cac697214" />

Here is a picture of me running `ipconfig` in the command prompt on the North Clinic PC:

<img width="534" height="308" alt="image" src="https://github.com/user-attachments/assets/d8e6519d-0b22-4796-8062-93557dd53de5" />

## Deliverable - Screenshot of PCs on different subnets pinging 

Here is the North Clinic PC pinging the North Office PC!

<img width="1135" height="597" alt="image" src="https://github.com/user-attachments/assets/31e484d1-f865-444c-b1fc-b65edb615d84" />

## Deliverable - North PC pinging South PC

Here is the North Visitor PC pinging the South Office PC!

<img width="915" height="567" alt="image" src="https://github.com/user-attachments/assets/dfad6cb0-f91b-42fa-ad7a-dd88a8166cef" />

## Deliverable - DNS Resolution

Here is a screenshot of my A records for `dhcp.station.three.com` and `dhcp.station.two.com`. Alongside this screenshot, I provided me renewing my network addresses, as well as pinging both station two and three!

<img width="993" height="576" alt="image" src="https://github.com/user-attachments/assets/6568b4c1-dbfc-4d34-b318-0ed53e02fe4f" />

## BONUS DELIVERABLES - 1 + 2: Finish South Wing & Finish configuring Counseling Center Edge Switch and clients

<img width="492" height="278" alt="image" src="https://github.com/user-attachments/assets/e2b8db0a-c147-4638-800e-94619c8eb355" />

Also, Counseling and South have the ability to ping all parts of the enterprise!

<img width="596" height="141" alt="image" src="https://github.com/user-attachments/assets/8897c966-cb91-4503-b9e0-59c22a91c361" />

## FINAL INFRASTRUCTURE

<img width="1146" height="728" alt="image" src="https://github.com/user-attachments/assets/1767642e-b05d-4acd-8471-098749828cd8" />

