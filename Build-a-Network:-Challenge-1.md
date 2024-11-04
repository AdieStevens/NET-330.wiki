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
