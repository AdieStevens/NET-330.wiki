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
