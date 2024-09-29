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

 
