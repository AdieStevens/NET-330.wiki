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

# Configure Interfaces in "Ranges" 