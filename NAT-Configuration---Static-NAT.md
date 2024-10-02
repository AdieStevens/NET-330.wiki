## Lab Overview

We want to configure static NAT on Router 1 to translate to the web server's local IP of 10.0.0.2 to a public address of 50.0.0.1

Network Diagram: We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2: 

![image](https://github.com/user-attachments/assets/41911098-9c1e-4901-88dd-1e25870ee96a)

## Part 1 - Configure Router Interfaces

**R1**

```
enable
configure terminal
hostname R1
interface fastethernet 0/0
ip address 10.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.2 255.0.0.0
no shutdown
exit
```

**R0**

```
enable
configure terminal
hostname R0
interface fastethernet 0/0
ip address 30.0.0.1 255.0.0.0
no shutdown
exit
interface serial 0/0/0
ip address 20.0.0.1 255.0.0.0
clock rate 64000
bandwidth 64
no shutdown
exit
```

## Part 2 - Configure Routing

**R1:**

```
ip route 30.0.0.0 255.0.0.0 20.0.0.1
```

**R0:**

```
ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

## Part 3 - Configure Static NAT on Router 1 

**Define "inside and "Outside" on your NAT Interfaces:**

```
interface fastEthernet 0/0
ip nat inside
exit
interface serial 0/0/0
ip nat outside
exit
```

**Create the Static Rule:**

```
ip nat inside source static 10.0.0.2 50.0.0.1
```
Now we can browse from our PC's to the servers public IP address 50.0.0.1