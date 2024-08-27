# Lab Description: 

In lab we had to build a physical network based off of this diagram in Cisco Packet Tracer: 

![image](https://github.com/user-attachments/assets/f46e9120-0427-4896-929a-3cc4c775335b)

  * 1841 Router
  * Netgear Switches
  * Kali Linux Thumbdrives fpr laptop and server
  * Two ethernet cables 
  * RJ45 Console Cable
  * Router Power Cable

This was our given subnets: 
* Subnet for Foster is 192.168.3.0/24 
* Subnet for Skiff is 192.168.1.0/24

The goal of the lab is to have a successful ping from the laptop to the server. 

# Configuring the Router 

We used PuTTY to enter the routers console. To do this you have to follow the steps below: 

1. Open Device Manager to see what COM port it is using
2. Connect cable to console port
3. Power on switch 
4. Open Putty
6. Under connection - go to serial and enter the following: 
  * Serial Line to Connect: COM port from Step 1
  * Bits per sec    :  9600 
  * Data bits       :     8 
  * Parity          :  none 
  * Stop bits       :     1 
  * Flow control    :  none
7. Under Session - Select Serial and change the COM port to the # from Step 1
8. Click Open - Hit Enter and you are now in the router console. 

Now we take the two switches and connect them to the router via an ethernet cable. 

* We connected our Foster switch to our FE 0/0 Port 
* We connected our Skiff switch to our FE 0/1 Port

Once that is done we can now configure our network interfaces
