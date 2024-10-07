## Lab Goals

**#1:**

Configure IP addressing/gateways on all PC's and Servers using the IP Subnet Table provided

**#2**

Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.(45 POINTS)

   * Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet services (such as the Burlington Telecom Server)

   * Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate entries in the table

   * Hint: access lists can have more than one network in them - just enter a "access-list 1 permit..." line for each network that is allowed (Skiff and Foster)

   * Remember: make sure to use an IP from the Champlain Public Network as the PAT pool address

   * Use Lab 6-2 as a reference for the configuration

**#3** 

Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server(15 POINTS)

   * You want Internet users to be able to access your internal Public web server - but it is using a private address

    * Pub Web Server is assigned a 192.168.7.0/24 address - but needs to be reached on a 219.93.144.0 address by BT server

   * Use Lab 6-1 as a reference

**This is the subnet we are following:**

![image](https://github.com/user-attachments/assets/55d1a1b6-8312-4598-9c96-611b765f3d14)

## Part 1

**Configure IP addresses with gateways on all PC's / Servers.**

This was done through the PC/Server IP configuration GUI following the subnet table above. 

## Part 2 

**Configuring PAT on CC Border Router**

```
#Set up on ip routing: 

ip route 0.0.0.0 0.0.0.0 219.93.144.2

# Define inside and outside interfaces

interface FE 0/0
ip nat inside
exit

interface FE 0/1
ip nat outside
exit

#Create an Address Pool for the public IP addresses that 192.168 clients can use. 

ip nat pool adie 219.93.144.20 219.93.144.20 netmask 255.0.0.0

#Create an access-list that defines which internal IP's can use this pool

access-list 1 192.168.1.0 0.0.0.255
access-list 1 192.168.3.0 0.0.0.255
access-list 1 192.168.7.0 0.0.0.255

ip nat inside source list 1 pool adie overload

show ip nat translation

```

## Part 3 

**Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server**

```
# Our inside and outside has already been set

# Set up static NAT Mapping

ip nat inside source static 192.168.7.2 219.93.144.9
```


