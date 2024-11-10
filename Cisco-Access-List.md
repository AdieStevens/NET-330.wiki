## Lab Overview: 

Here is our network that came fully configured: 

![image](https://github.com/user-attachments/assets/765b023f-34f5-4171-a917-da6f43f1b284)

**Goals:** 

**1: Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL**

* Rr is a typo - should be R2

* PC3 (192.168.11.10) should not be able to ping PC5 (192.168.30.10

* PC1 should be able to ping PC5

**2: Block network 192.168.10.0/24 from reaching the Internet.**

* On Router 2 serial 0/0/0, use an Extended ACL to prevent outbound packets from 192.168.10.0/24 from reaching the ISP address 200.200.200.1 

* PC1 should not be able to ping 200.200.200.1

* PC1 should be able to ping everything else

## Goal #1


