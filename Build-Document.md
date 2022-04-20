This page will include the build for each system that was configured so far.

[Network Topology ](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/Network-Topology)

# **Firewall** [FW Configs](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/FW01)

1.Wire firewall so that Network Adapter 1 is SYS265-A-WAN and Network Adapter 2 to SYS265-02-LAN-sys265-group8 (What ever your LAN is)

2.Open firewall and set WAN interface name to em0 and LAN interface name to em1

3.Select set interface IP address and set WAN ip to your designated WAN in our case 10.0.17.208 and the upstream gateway to 10.0.17.2, say no to any other settings

4.Set LAN ip to 172.16.1.2, set subnet bit count to 24, and say no to any other settings.

--Come back once wks01 is up and running

5.Open the pfsense webgui from wks01 by entering the firewall's LAN IP

6.Set hostname to fw01-final and domain to final.local

7.Set primary DNS to 8.8.8.8 and make sure to uncheck the box for "Block RFC1918 Private Networks"

# **Workstations** [Configs for WKS's ](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/Workstations)

1. Wire workstation so that the network adapter in on the LAN.

2. After booting up, set hostname to wks** (Whichever number the workstation is, use an 0 before the number if under 10)

3. Use the "Network and Sharing Center" under the control panel to set the IPv4 address of the system. (We used .100 .101 etc)

4. Return to the menu where hostname was set, join domain. **(DC and MGMT should be set up prior to domain join & a domain admin account is required)**


# **Domain Controllers**
DC 1: 
1. Wire appropriately in VSphere (Follow step 1 of FW)

2. Required to change admin password when initially starting dc1. 

3. Utilize sconfig to add the appropriate configurations for the box which can be found here: [Configs for DC's](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/Domain-Controllers)

4. Change computer's name appropriately 

5. Now to install AD Domain services as well as the AD Forest. Launch PowerShell into the command line and then use PowerShell to run: 

#Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

#Install-ADDSForest -DomainName final.local

6. Follow the prompts that are returned after running the commands above. If successful the server will be restarted once finished. 

7. Go to MGMT01 and create domains users and admins for our domain! DC1 should be finished and functioning

DC 2: 

1. Follow the same steps above and once you are at sconfig be mindful of: 

The DNS server should end in .13 not .12 which reflects back to DC02-finals IP address. 

2. Once  you exit sconfig you should run the following in PowerShell: 
#Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

3. Now to implement redundancy: 
#Install-ADDSDomainController -DomainName "final.local" -credential $(Credential of admin user account)

A window will appear requesting you to reply with the domain's admins credentials. Enter the admin password for DC2 and then press Y for Yes. If this is successfully performed you should have redundant AD services. 


# **Server Manager (MGMT)** [Configs for MGMT01](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/MGMT01)

1. Once you log in to the server manager open command prompt and run sconfig

2. From here set your IP to 172.16.1.14, Subnet to 255.255.255.0, Default Gateway to 172.16.1.2, and DNS to 172.16.1.12 (setting your dns to this is very important)

3. Set hostname updates to manual, join the final.local domain, and lastly change hostname to mgmt01-final

4. Log in as a domain user

5. Open the server manager application and click AD Add Roles and Features.

6. From here add the "AD DS and AD LDS Tools", "DHCP Server Tools", "DNS Server Tools", and "File Services Tools" features.

7. Lastly add the dc01-final server to the list of managed servers. If it does not appear after the changes above are made you can search for the DNS server. In server manager toggle to the DNS server panel. Once there right click and add new server. Once the panel opens search for dc01-final. This should now be visible as a DNS on the left of the DNS manager panel. Now anytime you wanted to add DNS records + ptrs you must enter them under dc01-final. They will appear for dc02-final as well (Redundant ADDS). To add pointers select dc01 as the server and under forward lookup zones right click. Then select new host. Type in the appropriate address and hostname for desired box and add it. Once added enter reverse lookup zones still in DNS manager under dc01-final. Here reload the screen or just ensure that the reverse record for said box is there. 


Domain Users

1. Open the Active Directory Users and Computers application

2. click on users and right click and create a new user

3. create a normal user and one that you are going to make into an admin user

4. Add the admin user to he domain Admins Group


DNS Records

1. open the DNS application

2. go to forward lookup zones under your domain and add a new A record for fw01-final, dc01-final, wks01-final, dc02-final, and wks02-final.

# DHCP01 & 02: 

For these CentOS 7 machines we used nmtui to network them

1. First login to the boxes with username: root and password: Ch@mpl@1n!22
2. Once you are in the box navigate to nmtui with: nmtui
3. Once inside nmtui add the appropriate configs, don't forget the CIDR notation at the end of IP address either! [Network Configurations ](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/DHCP-1-&-2)

Once your box is networked continue to set up the dhcp services on each box by following the steps in the link above^

here is our test video as well for milestone 2's requirement: [Explanation of Redundant DHCP](https://drive.google.com/file/d/1kvtDShOgCfzDrsRrLSakba2GXzZtKnSz/view?usp=sharing)
