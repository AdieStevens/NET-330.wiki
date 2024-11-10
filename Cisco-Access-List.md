## Lab Overview: 

Here is our network that came fully configured: 

![image](https://github.com/user-attachments/assets/765b023f-34f5-4171-a917-da6f43f1b284)

**Goals:** 

**1: Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL**

* PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10

* PC1 should be able to ping PC5

**2: Block network 192.168.10.0/24 from reaching the Internet.**

* On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1 

* PC1 should not be able to ping 200.200.200.1

* PC1 should be able to ping everything else

## Goal #1: 

**Router 3**

```
enable # enter password
conf t

# Start Configuration of Standard ACL and give it a name
ip access-list standard STND-1

# Specify a deny rule so that any traffic coming from 192.168.11.0/24 subnet using wildcard mask.
deny 192.168.11.0 0.0.0.255

# Allow all other traffic that does not mean the deny statement above
permit any

# Apply ACL on serial interface in the inbound direction (Inbound means theh ACL will filter traffic coming into the router on this interface)
exit
interface serial 0/0/0
ip access-group STND-1 in

# Save config
exit
exit
write memory
```

## Goal #2: 

**Router 2:**

```
enable # type password
conf t

# Start configuration of Extended ACL name EXTEND-1
ip access-list extended EXTEND-1

#Block 192.168.10.0 from reaching the internet
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1

#Allow any traffic that does not meet the deny statement for all source and destination IP's
permit ip any any

# Apply the Extended ACL to serial 0/0/0 interface in the outbound direction (meaning that the acl will filter traffic that is leaving the router through this interface
exit
interface serial 0/0/0
ip access-group EXTEND-1 out

# Save configurations
exit
exit
write memory
```
