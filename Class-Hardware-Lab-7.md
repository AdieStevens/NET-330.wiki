## Lab Goal

* Configure edge switch with appropriate VLANs
* Use bootable kali thumbdrives for PCs
* Configure MLS as Distribution Router and to act as Default GW for your local vlans
* Configure MLS with a default route to send traffic to 153.104.1.1 (border router)
* Internal PCs should be able to access the public web server (153.104.5.10)


**Here is our groups network:**

| Vlan Name | VLAN ID | Group   | Network Address | Subnet Mask | Default GW     |
|-----------|---------|---------|-----------------|-------------|----------------|
| Backbone  | 1       | All     | 153.104.1.0     | /24         | 153.104.1.60   |
| G6-Admin  | 600     | 6       | 172.16.60.0     | /24         | 172.16.60.1    |
| G6-Staff  | 610     | 6       | 172.16.61.0     | /24         | 172.16.61.1    |


## Part 1 - Configure MLS 