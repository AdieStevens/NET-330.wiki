## Lab Goal

* Configure edge switch with appropriate VLANs
* Use bootable kali thumbdrives for PCs
* Configure MLS as Distribution Router and to act as Default GW for your local vlans
* Configure MLS with a default route to send traffic to 153.104.1.1 (border router)
* Internal PCs should be able to access the public web server (153.104.5.10)


**Here is our groups network:**

| Vlan Name | VLAN ID | Group   | Network Address | Subnet Mask | Default GW     |
|-----------|---------|---------|-----------------|-------------|----------------|
| Backbone  | 1       | All     | 153.104.1.0     | /24         | 153.104.1.60   |
| G6-Admin  | 600     | 6       | 172.16.60.0     | /24         | 172.16.60.1    |
| G6-Staff  | 610     | 6       | 172.16.61.0     | /24         | 172.16.61.1    |


## Part 1 - Configure MLS 

First we wanted to configure our multi layer switch

```
# Erase any old configurations 

write erase
relaod

#Elavate and configure terminal

enable
conf t

#enable routing and set hostname

ip routing
set hostname G6-MLS

#Configure VLANS 

vlan 600
name G6-Admin
interface vlan 600
ip address 172.16.60.1 255.255.255.0

vlan 610
name G6-Staff
interface vlan 610
ip address 172.16.61.1 255.255.255.0

interface vlan 1
ip address 153.104.1.60 255.255.255.0

exit

#Configure Interfaces

int GigabitEthernet 1/0/1 #Our ethernet connected to our core switch
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 600
switchport trunk allowed vlan add 610
switchport trunk allowed vlan add 1

int GigabitEthernet 1/0/2 #Our ethernet connected to the public web server at 153.104.5.10
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 600
switchport trunk allowed vlan add 610
switchport trunk allowed vlan add 1

```