## Lab Overview: 

Here is the packet tracer lab given to us:

![image](https://github.com/user-attachments/assets/4d05da30-a0ce-4a00-b327-c71854bafe29)

Now the goal of this lab is we want to create what a mini site-to-site VPN would look like between Champlain and MiddleBury

**Champlain Router:**

```
enable 
conf t
interface FastEthernet 0/0
ip address 216.93.144.2 255.255.255.0
no shutdown
interface FastEthernet 0/1
ip address 172.16.84.1 255.255.255.0
no shutdown
ip route 0.0.0.0 0.0.0.0 216.93.144.1
access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255 
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 140.230.18.2
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 101
exit
interface FastEthernet 0/0
crypto map VPN-MAP
```

**VTEL Router:**

```
enable
conf t
interface FastEthernet 0/0
ip address 216.93.144.1 255.255.255.0
no shutdown
interface FastEthernet 0/1
ip address 140.230.18.1 255.255.255.0
no shutdown
```

**Middlebury Router:**

```
enable 
conf t
interface FastEthernet 0/0
ip address 140.230.18.2 255.255.255.0
no shutdown
interface FastEthernet 0/1
ip address 192.168.25.1 255.255.255.0
no shutdown
ip route 0.0.0.0 0.0.0.0 140.230.18.1
access-list 101 permit ip  192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255 
crypto isakmp policy 10
encryption aes 256
authentication pre-share
group 5
exit
crypto isakmp key NET330 address 216.93.144.2
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Champlain
set peer 216.93.144.2
set transform-set VPN-SET
match address 101
exit
interface FastEthernet 0/0
crypto map VPN-MAP
```

**Champlain & Middlebury Servers:**

Just make sure to go into **IP Configuration** and give the appropriate ip address, subnet and gateway - I forgot to do this and it sent me down an unnecessary rabbit hole

**Review:**

The instructions were pretty thorough for this lab so it wasn't that bad. The only thing I would suggest is create some sort of network table to decipher between private and public addresses so you do not get them mixed up. 