# Lab Overview

In this lab we wanted to create the network below on actualy physical switches and end devices: 

![image](https://github.com/user-attachments/assets/c29d0add-6d88-4141-ab83-27867180352f)

The end goal was to be able to ping **Central-Clinic PC** to **Central-Admin PC**

Here is our following network we used: 

| VLAN Name      | VLAN # | Net/Mask          | Default Gateway |
|----------------|--------|-------------------|-----------------|
| Central Clinic | 200    | 192.168.20.0/24   | 192.168.20.1    |
| Central Admin  | 210    | 192.168.21.0/24   | 192.168.21.1    |


# Step 1

To start we got all our neccessary hardware: 

1. 3 Cisco Switches (3750’s)
2. 3 Power Cables
3. 1 Console Cable
4. 4 Ethernet Cables
5. 2 USB Kali Drives

# Step 2 

Then we started first by using a console cable and remotely into each switch via PuTTY to configure them. 



