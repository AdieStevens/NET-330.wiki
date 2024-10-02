## Lab Overview: 

In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

For this lab,  we are going to configure the topology below so that the private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

![image](https://github.com/user-attachments/assets/6b790e40-9e73-4391-a118-9b911c5518ff)

## Part 1 - Configure Router Interfaces: 

**R1**

```
Enable
Conf t
Hostname R1
Interface fastethernet 0/0
Ip address 192.168.0.1 255.255.255.0
No shutdown
Exit
Interface serial 0/0/0
Ip address 30.0.0.1 255.0.0.0
No shutdown
Exit
```

**R2**

```
Enable
Conf t
Hostname R2
Interface fastethernet 0/0
Ip address 20.0.0.1 255.0.0.0
No shutdown
Exit
Interface serial 0/0/0
Ip address 30.0.0.2 255.0.0.0
No shutdown 
Exit
```

## Part 2 - Configure Routing

**R1**

We want to set the default route to router 2

```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

At this point there is still not connectivity between the PC's and the external networks/server. 

## Part 3 - Configure PAT on Router 1 

**Defining "inside" and "outside" interfaces**

```
Interface fastethernet 0/0
Ip nat inside
Exit
Interface serial 0/0/0
Ip nat outside
exit
```

**Creating Address Pool named "test" for Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)**

```
Ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

**Creating an access-list that defines which internal IP's can use the Public Pool test**

```
access-list 1 permit 192.168.0.0 0.0.0.255
```

**Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.**


```
ip nat inside source list 1 pool test overload
```

**Now** browse to 20.0.0.2 from any PC this will trigger the translation. Now in router 1 to verify PAT we can use the `sh ip nat translation` command which will show how TCP ports are used to track connections in the NAT Table: 

![image](https://github.com/user-attachments/assets/c147f6fc-1b46-4c29-acda-8bd935e6c124)


