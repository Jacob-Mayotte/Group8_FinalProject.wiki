This page will include the build for each system that was configured so far.



# **Firewall**

1.Wire firewall so that Network Adapter 1 is SYS265-A-WAN and Network Adapter 2 to SYS265-02-LAN-sys265-group8 (What ever your LAN is)

2.Open firewall and set WAN interface name to em0 and LAN interface name to em1

3.Select set interface IP address and set WAN ip to your designated WAN in our case 10.0.17.208 and the upstream gateway to 10.0.17.2, say no to any other settings

4.Set LAN ip to 172.16.1.2, set subnet bit count to 24, and say no to any other settings.

--Come back once wks01 is up and running

5.Open the pfsense webgui from wks01 by entering the firewall's LAN IP

6.Set hostname to fw01-final and domain to final.local

7.Set primary DNS to 8.8.8.8 and make sure to uncheck the box for "Block RFC1918 Private Networks"

# **Domain Controllers**
DC 1: 
1. Wire appropriately in VSphere (Follow step 1 of FW)

2. Required to change admin password when initially starting dc1. 

3. Utilize sconfig to add the appropriate configurations for the box which can be found here: [Configs for DC's](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/Domain-Controllers)

4.  Change computer 