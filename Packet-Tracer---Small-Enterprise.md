## Pre-Lab

1. Open Packet Tracer and go to - Options - Preferences - Miscellaneous
2. Set Auto File Backup Interval to 1 minute
3. Save your workspace as NET-330-Lab-5-1-name
 * You need to save the file before auto backup starts working

## Design: 

**First** we wanted to create a subnet table to cleary define our VLANs and addresses so that we can easily look at them throughout our lab to avoid mistakes. 

**Subnet Design Table:**

**Network:** `10.20.0.0/8`

| VLAN | VLAN_NAME  | Hosts Needed | Network    | Netmask        | Router Address |
|------|------------|--------------|------------|----------------|----------------|
| 110  | Clinic     | 300          | 10.20.0.0  | 255.255.254.0  | 10.20.0.1      |
| 120  | Visitor    | 300          | 10.20.2.0  | 255.255.254.0  | 10.20.2.1      |
| 130  | Office     | 300          | 10.20.4.0  | 255.255.254.0  | 10.20.4.1      |
| 140  | Counseling | 150          | 10.20.6.0  | 255.255.255.0  | 10.20.6.1      |
| 1    | default    | 150          | 10.20.7.0  | 255.255.255.0  | 10.20.7.1      |

**Next** we want to design our network in packet tracer using the following devices: 

**1.** 1 3560-24PS multilayer switch

**2.** 6 2960-24TT switches

**3.** 2 Server-PTs

Then distrubute these according to the layer we were told to put them on. In packet tracer so far it looked like this: 

![image](https://github.com/user-attachments/assets/476fdf5e-7b35-4b1a-a340-8ad7d0d90a85)

## Build

After we finished our design now we want to configure out devices.

**Hospital Router:**

Enable Routing 

```
ip routing 
```

Add Vlans to Router

```
vlan 110 
name Clinic

vlan 120
name Visitor

vlan 130
name Office

vlan 140
name Counseling
```

Adding IP addresses to VLAN Interfaces 

```
vlan 110
Interface vlan 110
Ip address 10.20.0.1 255.255.254.0
No shutdown

vlan 120
Interface vlan 120
Ip address 10.20.2.1 255.255.254.0
No shutdown

Vlan 130
Interface vlan 130
Ip address 10.20.4.1 255.255.254.0
No shutdown

Vlan 140
Interface vlan 140
Ip address 10.20.6.1 255.255.255.0
No shutdown

Vlan 1 
Interface vlan 1
Ip address 10.20.7.1 255.255.255.0
No shutdown
```

Configure Trunk ports to connect to core switches

```
Switchport trunk encapsulation dot1q
Switchport mode trunk
Switchport trunk allowed vlan add 1 # Did this same thing with 110, 120, 130 and 140 
```

**North & South Core Switch:**

Add VLANS

```
vlan x (110,120,130,140)
name x
```

Configure trunk ports to connect router and edge switch

```
# GigabitEthernet0/1 - This is to connect to router

interface GigabitEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan x
switchport trunk remove x # (don't really NEED to do this)

# FastEthernet0/1 - This is to connect to edge switch

interface FastEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan x
switchport trunk remove x

```


**North & South Wing Edge Switch:**

Add VLANS

```
# Same as before not typing it out again
```

Assign 6 ports to Clinic VLAN 

```
interface range Fastethernet 0/4-9
switchport access vlan 110
```

Assign 4 ports to Visitor VLAN

```
interface range FastEthernet 0/10-13
switchport access vlan 120
```

Assign 6 ports to Office

```
interface range FastEthernet 0/14-19
switchport access vlan 130
```

Configure trunk port to connect core switch

```
interface FastEthernet0/1
Switchport trunk encapsulation dot1q
Switchport mode trunk
Switchport trunk allowed vlan x
Switchport trunk remove x
```

**Data-Center-Core Switch:**

This one was really easy because my VLAN 1 was the only one needed on this switch, sense vlan 1 is the defualt it is on every switch so no need to configure. All I did was **connect Data-Center-Core to Router** with FA0/1 - FA0/1

**DHCP Server:**

DHCP Network Config: 

IPv4: `10.20.7.2`

Subnet: `255.255.255.0`

Gateway: `10.20.7.1`

Creating DHCP Pools for the client VLANS: 

* Followed my old documentation found [here](https://github.com/AdieStevens/NET-330/wiki/DHCP-Server-in-Packet-Tracer)

* Then just adjusted the network configs according to my subnet table

**Remember** to turn dhcp services "on" in the PT services window: 

![{34CEC853-4880-41CE-97FA-46C82B636662}](https://github.com/user-attachments/assets/9b78105e-72e6-49a3-b450-6d4e0bb314ec)

**Then** connect server to Data Cetner Core switch

Setting Helper Addresses: 

```
#In router

Interface Vlan x 
Ip helper-address 10.20.7.2
# DO This for every VLAN
```

**DNS:**

DNS Network config: 

IPv4: `10.20.7.3`

Gateway: `10.20.7.1`

Subnet Mask: `255.255.255.0`

**Then** Connect to Data-Center-Core

**Enable** DNS services: 

![{D2B94BBD-2EBB-4156-8875-E5005C3BB52E}](https://github.com/user-attachments/assets/83775d03-906e-481b-b840-9a45650311f0)

**Created** A records from my two servers: 

![{3B341DC3-1920-41F7-9F3F-647895C6D962}](https://github.com/user-attachments/assets/9f45b836-7d0c-4370-899e-1cafc21004f1)

**Updated** DHCP server to assign DNS Server to clients 



