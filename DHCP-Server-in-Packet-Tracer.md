# Key Notes/Takeaways

**How to create pools and working with serverPool**

It is pretty straight forward in the packet tracer router interface. However, for creating pools through CLI, follow directions below after taking in account the example: 

**Example:** Say you want to create a serverPool for your Student Lab #2. Take the following network configurations in this example: 

Default Gatway: `10.3.12.65`
Subnet Mask: `255.255.255.192`
Starting IP address: `10.3.12.80`
Max Host: `35`

**NOTE:** In this case we already have our router set up with our network addresses to VLANS. 

enable 

conf t

1. `ip dhcp excluded-address 10.3.12.1 10.3.12.79`

2. `ip dhcp excluded-address 10.3.12.1 10.3.12.79`

3. `ip dhcp pool StuLab2`

4. `network 10.3.12.0 255.255.255.192`

5. `default-router 10.3.12.65`

6. `dns-server 0.0.0.0`

7. `exit`

8. `exit`

9. `write memory`


**Assing ip helper-address**

We need our vlans to talk to our DHCP somehow and to do this we need to set up an **Relay Agent**. The relay agent will be the IP Address of our DHCP server (10.3.10.2)

1. `enable`

2. `conf t`

3. `interface vlan x`

4. `ip helper-address 10.3.10.2`

**Issues Encountered**

Only issue I ran into was going manually into the desktop and changing my network configurations to DHCP rather than static. Theoretically this should work... but it didn't for me. To fix this I simply went into command prompt and did the following command: 

`ipconfig /renew`