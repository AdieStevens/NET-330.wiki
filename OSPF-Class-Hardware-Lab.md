## Lab Goal:

Build the following network below: 

![image](https://github.com/user-attachments/assets/a1321640-88eb-4e68-b095-61537689292f)

However, we want to make it so West-PC can ping East-PC without setting static routets. We want to do this using OSPF. Here is our Network table we will be following: 

| Network Name                 | Network Address | Subnet Mask     | Default Gateway | Router acting as Gateway |
|------------------------------|-----------------|-----------------|-----------------|--------------------------|
| Border-to-Data Center         | 10.17.1.0       | 255.255.255.248 | 10.17.1.1       | Border                   |
| East-Router2 to Data Center   | 10.17.1.20      | 255.255.255.252 | 10.17.1.21      | East-Router              |
| DataCenter-to-WestRouter4     | 10.17.1.32      | 255.255.255.252 | 10.17.1.33      | Data Center-Router       |
| East                          | 10.17.20.0      | 255.255.255.0   | 10.17.20.1      | East-Router              |
| West                          | 10.17.40.0      | 255.255.255.0   | 10.17.40.1      | West-Router              |

## Border-Router 1 Configurations:

```
#Erase all old configs
write erase
reload

#Set IP address for interface
ip address 10.17.1.1 255.255.255.248
no shutdown
exit

#Enable OSPF
router ospf 1

#Add physical connections to OSPF table
network 10.17.1.0 0.0.0.7 area 0
```

## DataCenter-Router3 Configurations

```
# Defining VLANS
vlan x
ip address 10.17.1.2/29
vlan x
Ip address 10.17.1.22/30
vlan x
Ip address 10.17.1.33/30

# Setting interfaces

Interface ge1/0/1
switchport access vlan 100
Interface ge1/0/2
switchport access vlan 110
Interface ge1/0/3
switchport access vlan 120

# Setting up OSPF

router ospf 1
network 10.17.1.1 0.0.0.7 area 0
network 10.17.1.20 0.0.0.3 area 0
network 10.17.1.32 0.0.0.3 area 0
```

## West-Router4 Configurations

```
# Configure interfaces
Int fa0/0 #to datacenter
Ip address 10.17.1.34 255.255.255.252
No shut

Int fa0/1 #West-Net
Ip address 10.17.40.1 255.255.255.0
No shut

# Configuring OSPF

ip routing
router ospf 1
network 10.17.40.0 0.0.0.255 area 0
network 10.17.1.32 0.0.0.3 area 0

```

## East-Router2 Configurations:

```
# Configuring interfaces: 

Int fa0/0
Ip address 10.17.1.21 255.255.255.252
No shut

Int fa0/1
Ip address 10.17.20.0 255.255.255.0
No shut

#Configuring OSPF 

router ospf 1
Network 10.0.17.20.0  0.0.0.255 area 0
Network 10.0.17.1.21  0.0.0.7 area 0
```
