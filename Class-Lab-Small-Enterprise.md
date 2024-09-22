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

# Step 3 

**Next** we wanted to configure our switches. **BUT** first we needed to factory reset our switches because there appeared to be a previous password set on the switch that we did not know. We did this by unplugging the switch, then holding down the mode button and plugged the switch button back in. After this we recieved the text signifying that the switch was put in recovery mode. 

From here we did: 

```
# Initalize the flash file system
flash_init

# View the contents of flash
dir flash:

# Delete the configuration and VLAN information
del flash:config.text
del flash:vlan.dat

# Boot the switch
boot
```

After this, we restarted our switches and then they were reset so now we could continue on with our configurations. 

# Step 4

**Configuring our North Central and South Central switches**. 

This was our configuration on both switches: 

```
# Elevate the terminal
enable

# Enter the configuration terminal
configuration terminal

# Change the hostname 
# North-Central-Switch ONLY:
hostname North-Central-Switch
# South-Central-Switch ONLY:
hostname South-Central-Switch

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

# Select the GigabitEthernet2/0/2 interface 
int GigabitEthernet2/0/2

# Set the switchport mode to trunk and the encapsulation method to dot1q
switchport trunk encapsulation dot1q
switchport mode trunk

# North-Central-Switch ONLY: Set trunk access for the newly created VLAN 200 (Central Clinic)
switchport trunk allowed vlan add 200

# South-Central-Switch ONLY: Set trunk access for the newly created VLAN 210 (Central Admin)
switchport trunk allowed vlan add 210

# Exit out of the configuration terminal and save the running configuration to the startup configuration 
exit
exit
copy run start
```

# Step 5

**Configure our Kali Linux machines**

This was pretty straight forward - each kali linux was given an IP address depending if they were clinic machine or admin. 

**Clinic Machine:**

**IPv4:** `192.168.20.2`

**Netmask:** `255.255.255.0`

**Hostname:** `Central-Clinic-PC`

**Admin Machine:**

**IPv4:** `192.168.21.2`

**Netmask:** `255.255.255.0`

**Hostname:** `Central-Admin-PC`

Once this was **complete**. Our `Central-Admin-PC` and `Central--Clinic-PC` could successfully ping one another. 