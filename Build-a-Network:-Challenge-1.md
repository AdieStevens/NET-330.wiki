## Lab Goal: 

For this lab we want to be able to have **User-Laptop** and **DataCenter-Station** laptop be able to ping **Montreal Laptop** by assigning appropriate interfaces, vlans and configuring OSPF on all routers. 

Here is what our small network looked like: 

![image](https://github.com/user-attachments/assets/490efeff-ea05-4057-aeba-5d4f6a99713b)

## MTL-Router Configuration

```
# Assign Interfaces 

enable 
conf t
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shut
exit 

interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shut
exit

# Configuring OSPF

router ospf 1 
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
```

## BTV - Router

```
# Assign Interface

enable
conf t
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shut
exit

interface Serial 0/1/0 
ip address 172.16.0.1 255.255.255.252
no shut

# Configuring OSPF

routeer ospf 1
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
```

## BTV-MLS

```
# Configuring VLANS

enable 
conf t
vlan 5
name BTV-users
exit

vlan 6
name BTV-DC

vlan 10
name BTV-Gateway

interface vlan 8
no shut
ip address 172.16.5.1 255.255.255.0

interface vlan 9
no shut
ip address 172.16.6.1 255.255.255.0

interface vlan 10
no shut
ip address 172.16.10.2 255.255.255.0

# Assigning VLANs to ports

interface range FastEthernet 0/2
switchport access vlan 8

interface range FastEthernet 0/6
switchport access vlan 9

interface range FastEthernet 0/1
switchport access vlan 10

# Configuring OSPF

router ospf 1 
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0

```

