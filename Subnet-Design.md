# Navigating Cisco Switch/Router

**1. User EXEC Mode**

This is the default mode after logging in and you cannot make configuration changes and it will look something like this

`Switch/Router_Name>`

**2. Priviledged EXEC Mode**

The purpose of this mode is it allows access to more advanced monitoring commands and you can enter config mode. To enter this mode type the following command:

`enable`

Then the command line will look something like this: 

`Switch/Router_Name#`

**3. Global Configuration Mode**

This mode allows you to configure the device at a global level such as setting up system-wide configurations. To get to this mode you can do it in multiple ways:

`configure terminal`

`conf t` 

**4. Interface Configuration Mode**

This mode allows you to configure interfaces: 

`interface fastethernetx/x`

`interface gigabutethernetx/x`

You will know you are here when it looks like this: 

`Switch/Router_Name(config-if)#`

**5. VLAN Configuration Mode**

This mode allows you to configure requested Vlans: 

`vlan x`

You will know you are here when it looks like this: 

`Switch/Router_Name(config-vlan)#`

# Creating VLANS on switch

**Creating VLANS on a switch is very easy. For example: say we want to create VLAN number 100 called myvlan:**

`switch> enable `

`switch# conf t `

`switch(config)# vlan 100 `

`switch(config-vlan)#name myvlan `

# Setting Access & Trunk ports on switch

**Configuring Trunk Ports on Switch: Lets say you want to create a trunk port on FastEthernet 0/4 and add VLANs 100 & 200. (NOTE: you must start in conf terminal for this to work)** 

`interface FastEthernet 0/4`

`switchport trunk encapsulation dot1q`

`Switchport trunk allowed vlan 100 add`

`Switchport trunk allowed vlan 200 add`

**Lets say you want to remove vlan 200**

`Switchport trunk allowed vlan 200 remove`

**Configuring Access Ports on Switch: Lets say you want to create an access port on FastEthernet0/3 for VLAN 220 (NOTE: you must start in conf terminal for this to work)**

`interface FastEthernet 0/3`

`switchport mode access`

`switchport acess vlan 220`

**Now the nice thing about access ports is it can only allow one vlan. So if you make a mistake you can just do that command again with your preferred VLAN and it will boot the other one off**


# Configure Interfaces in "Ranges" 

**Lets say you want to put a vlan 200 on FastEthernet Ports 1-8. You can do so with the follow command (NOTE: you have to be in conf terminal for this to work) **

`interface range FastEthernet 0/1-8`

That defines your range. Now you can tell this range what vlan it should use: 

`switchport access vlan 200`

# Enable Routing on Multi-Layer Switche

**Say you have a multi-layer switch you want to use as a router. (NOTE: you have to be in conf terminal for this to work)**

`ip routing`

This turns on routing on the multilayer switch

`interface vlan x` 

This brings you into vlan interface config mode

`ip address 10.0.0.1 255.255.255.0`

This sets the ip address of 10.0.0.1 for vlan x on a routing switch

**NOTE:** This only needs to be set on the router-switch acting as the gateway for the vlan


