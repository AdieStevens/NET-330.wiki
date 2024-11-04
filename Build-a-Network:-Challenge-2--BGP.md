## Lab Goal

This lab is an extension from Challenge 1.  The goal is to use BGP to extend network connectivity to a Partner Network and a Customer Network. 

The final goal is to ping from **Customer-Laptop** to **DataCenter-Laptop**. Below is the following network we are configuring: 

![image](https://github.com/user-attachments/assets/57e94914-bb17-4885-8743-1b893601c58e)

## MTL - Router Configurations

This was kept the same as we configured in Challenge 1: 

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

## BTV-MLS:

This MLS was also kept the same as we configured in Challenge 1 (**NOTE:** Only **BTV-MLS** and **MTL-Router** did not need any reconfiguration) 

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

This is almost the same as the first challenge first we want to set up ospf and configure interfaces like before: 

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

**However,** now we want to set up a default static routte, enable BGP, define BGP neighbor relationship, redistrubute routes learned from OSPF and finally advertise the network. Here is how this was done: 

```
# Setting static route on router so that any traffic with a destination that isn't already in the routing table will be forwarded to the specified next-hop ip address

ip route 0.0.0.0 0.0.0.0 192.168.2.1

# Enable BGP

router bgp 3033

# Define a BGP neighbor relationship

neighbor 192.168.2.1 remote-as 1010

# Redistrubute routes learned from OSPF

redistribute ospf 1

# Advertise the network

network 192.168.2.0 mask 255.255.255.252
```

## Vermont-ISP-Router

```
# Assign Interfaces

interface FastEthernet 0/0
ip address 192.168.1.1 255.255.255.252
no shut
exit

interface FastEthernet 0/1
ip address 192.168.2.1 255.255.255.252
no shut

# Enable bgp

router bgp 1010

# Define Neighbors

neighbor 192.168.2.2 remote-as 3033
neighbor 192.168.1.2 remote-as 2054

# Advertise Network

network 192.168.1.0 mask 255.255.255.252

```

## Pacific-ISP-Router

```
# Assign Interfaces

interface FastEthernet 0/0
ip address 192.168.1.2 255.255.255.252
no shut

interface FastEthernet 0/1
ip address 192.168.3.1 255.255.255.252
no shut

interface Serial 0/1/0
ip address 192.168.4.1 255.255.255.252
no shut

#Enable BGP 

router bgp 2054

# Define Neighbors: 

neighbor 192.168.1.1 remote-as 1010
neighbor 192.168.3.2 remote-as 34908
neighbor 192.168.4.2 remote-as 5132

#Advertise Network: 

network 192.168.3.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
```

## Partner-Co-Router

```
# Assign Interfaces: 

interface FastEthernet 0/0
ip address 192.168.3.2 255.255.255.252
no shut

interface FastEthernet 0/1
ip address 10.15.6.1 255.255.255.0
no shut

# Enable BGP

router bgp 34908

# Define neighbor

192.168.3.1 remote-as 2054

# Advertise Network

network 10.15.6.0 mask 255.255.255.0
```

## Customer-Router

```
#Assign Interfaces

interface FastEthernet 0/0
ip address 10.200.24.1 255.255.255.0
no shut

interface Serial 0/1/0
ip address 192.168.4.2 255.255.255.252
no shut

#Enable BGP

router bgp 5132

#Define Neighbor

neighbor 192.168.4.1 remote-as 2054

#Advertise Network

network 10.200.24.0 mask 255.255.255.0
```