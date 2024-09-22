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

Then we started **first** by configuring our router (**Central-MLS**) by remoteting into the MLS with a cable console via PuTTY. Here is what was configured below: 



```

# Erase the current configuration
write erase

# Reboot the switch
reboot

```

Wait to reboot - may take **awhile**. Then: 

```
# Elevate the terminal
enable

# Enter the configuration terminal
configuration terminal

# Enable routing
ip routing

# Set the hostname of the switch
hostname Central-MLS

# Configure VLAN 200
vlan 200
name Central-Clinic
ip address 192.168.20.1 255.255.255.0

# Configure VLAN 210
vlan 210
name Central-Admin
ip address 192.168.21.1 255.255.255.0

# Exit out of the VLAN configuration
exit

# Configuring the GigabitEthernet2/0/1 interface
int GigabitEthernet2/0/1
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 210

# Configuring the GigabitEthernet2/0/2 interface
int GigabitEthernet2/0/2
switchport trunk encapsulation dot1q
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 210

# Exit out of the configuration terminal and save the running configuration to the startup configuration 
exit
exit
copy run start

```

Next we configured our **North-Central-Switch: **

