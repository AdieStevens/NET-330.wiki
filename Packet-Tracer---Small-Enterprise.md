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


**North & South Core Switch:**


**North & South Wing Edge Switch:**


**Data-Center-Core Switch:**


**DHCP Server:**


**Clients in North Wing Edge:**


**DNS:**


