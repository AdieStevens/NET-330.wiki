# Lab Overview

**This was the same exact steps as [Simple Network Hardware Lab](https://github.com/AdieStevens/NET-330/wiki/Simple-Network-Hardware-Lab), EXCEPT instead we replaced skiff server with a DHCP Server**

**Cisco Router**

All the interfaces were the same as before, however, we had to add a relay agent on our cisco router so that it could obtain broadcast addresses from the Foster network and communicate that with our DHCP server. 

To do that, you would use the following command: 

`IP helper-address x.x.x.x` the x's being your DHCP Server address 

You would use this command on whatever interface you have that is not on the DHCP servers network. 

**Setting up DHCP in kali**

Installing DHCP

`sudo apt install isc-dhcp-server`

Editing your dhcp interface

`nano /etc/default/isc-dhcp-server` 

Edit to `INTERFACESv4="ethX"`