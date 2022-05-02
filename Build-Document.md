This page will include the build for each system that was configured so far.

[Network Topology ](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/Network-Topology)

# **Firewall** 
[FW Configs](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/FW01)

1.Wire firewall so that Network Adapter 1 is SYS265-A-WAN and Network Adapter 2 to SYS265-02-LAN-sys265-group8 (What ever your LAN is)

2.Open firewall and set WAN interface name to em0 and LAN interface name to em1

3.Select set interface IP address and set WAN ip to your designated WAN in our case 10.0.17.208 and the upstream gateway to 10.0.17.2, say no to any other settings

4.Set LAN ip to 172.16.1.2, set subnet bit count to 24, and say no to any other settings.

**pfsense**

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


DNS Configurations: 

Records

1. open the DNS application

2. go to forward lookup zones under your domain and add a new A record for fw01-final, dc01-final, wks01-final, dc02-final, and wks02-final.

# DHCP01 & 02: 

For these CentOS 7 machines we used nmtui to network them

1. First login to the boxes with username: root and password: Ch@mpl@1n!22
2. Once you are in the box navigate to nmtui with: nmtui
3. Once inside nmtui add the appropriate configs, don't forget the CIDR notation at the end of IP address either! [Network Configurations ](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/DHCP-1-&-2)

Once your box is networked continue to set up the dhcp services on each box by following the steps in the link above^

here is our test video as well for milestone 2's requirement: [Explanation of Redundant DHCP](https://drive.google.com/file/d/1kvtDShOgCfzDrsRrLSakba2GXzZtKnSz/view?usp=sharing)


# **Server Manager/Ansible (MGMT02)**

**Setup**

1. Once logged in create a new sudo user (in our case it is deployer)

2. Create a netplan to configure the server 

(Here is ours)

![image](https://user-images.githubusercontent.com/70865313/164354003-fec06b8c-e31d-4081-bfd8-cbd7afa0f14d.png)

3. Now that you have an IP added the server to DNS in your MGMT01

4. Install Ansible with this command `sudo apt install ansible sshpass python3-paramiko`

5. Create a file in the sudoers.d directory found in the etc directory and give it a name of your choice (we named it final)

6. Format it like this with deployer being replaced by the named user you want to use ` deployer      ALL=(ALL)      NOPASSWD: ALL` this will allow the deployer user to access your other devices without a password.

7. Make a directory named ansible and within it create a roles directory.

8. Now create a file named inventory.txt, this is where you are gonna store the names of all devices that are being managed by this server.


[**Ansible Playbooks**](https://github.com/Jacob-Mayotte/Group8_FinalProject/wiki/Ansible-Playbooks)



# **Docker / Mediawiki**
***

**Docker Install**
1. Confirm system is wired correctly

2.  Apply network configuration listed on Docker Tab

3. Update preexisting list of packages using: `sudo apt update`

4. Install perquisite packages to allow use over HTTPS: `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
5. Next, obtain the GPG key for Docker’s official repository: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
6. Now, add Docker’s repository to APT sources: `sudo add-apt-repository “deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable”`
7. Update package database with the packages from the recently added repo: `sudo apt update`
8. Install docker: `sudo apt install docker-ce`
9. Test Docker’s functionality `docker run hello-world`
**Arch Linux Container**
1.	Download the newest release (In our case it was 1.27.4) using `sudo curl -L https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`
2.	To make sure we are able to use the docker-compose command run the following to change permissions: `sudo chmod +x /usr/local/bin/docker-compose
**Docker Web Application**
1.	`Docker run -d -P training/webapp pyton app.py`
2.	To verify port activity use `docker-compose ps`
**MediaWiki installation**
1.	To create a new container for mediawiki on both system port 80 and the container’s port 80 use: `docker run -d –name=mediawiki -p 80:80 linuxconfig/mediawiki
2.	A new database should be created using: `docker exec -it mediawiki mysqladmin -uadmin -ppass create (insert name here) `



**Connecting Other Systems (Linux)**



1. To first enable SSH from MGMT02 to the desired device create a private key on MGMT02 with the `ssh-keygen` command

2. Make sure that you create a sudo user on the system that you are connecting to with the same name and password as the one you made on MGMT02 (deployer) 

3. Create the exact same file in sudoers.d that you made for MGMT02 in the new system ` deployer      ALL=(ALL)      NOPASSWD: ALL`

4. From MGMT02 share the private key with the 'ssh-copy-id' command and follow it with the device you are sending it to + the domain 
ex.) `ssh-copy-id util-final.final.local`

5. Now you should be able to ssh into the new device from MGMT02

6. To connect with ansible add the name of the targeted system to your inventory.txt file

**Connecting Other Systems (Windows)**

1. First check if you have the OpenSSH service already running on the windows system, if not run these commands to install and enable it
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

`Set-Service -Name sshd -StartupType 'Automatic'`

2. Now send the key with the `ssh-copy-id` command

3. Now that the service is enabled you should be able to SSH into the system from mgmt02

4. To add this to ansible you will open inventory.txt and create a new group named windows, do this by putting the word windows between []. ex. [windows]

5. Then put the system name under that group header.

6. Follow that with the line ansible_shell_type = powershell, this will make it so ansible goes to powershell instead of command line.


# Configuring DHCP Service: 
1. Install the service with: sudo yum install -y dhcp (Finish the prompts then proceed)
2. Elevate to root so you can access the files: sudo -i 
3. Navigate to /etc/dhcp/dhcpd.conf (Either go directory by directory or use vi before /etc)
4. Once you are in the file add the following after the commented lines: 

subnet 172.16.1.0 netmask 255.255.255.0 {
option routers 172.16.1.2;
option subnet-mask 255.255.255.0;
option domain-name "final.local";
option domain-name-servers 172.16.1.12, 172.16.1.13;
range 172.16.1.100 - .125 (DHCP01's range) 172.16.1.126 - .150 (DHCP02's range);
}
(NOTE THE SPLIT OF THE RANGES. Split the range in half and assign appropriately to correct dhcp server) 

Don't forget to write and save the dhcp config file with: ESC, followed by :wq

5. With the changes made we should be able to start the service by running: systemctl start dhcpd 
If this is successful run: systemctl enable dhcpd so you don't have to start the service everytime you start the box 

6. We must allow DHCP service requests through our firewalls, so for each machine run: 
firewall-cmd --add-service=dhcp --permanent if done correctly it should return success. Reload the firewall: firewall-cmd --reload
Make sure the changes were applied to the firewall with: firewall-cmd --list-all (Should see under services dhcp)


# Installation of DFS tools and creation of shares + replication: 
Now sense the servers are both added into server manager and are in the domain we can make the box's function as expected.  
1. Under server manager in mgmt01 select manage, then add roles and features. Select dfs1-final. Then select add role and features. For the server roles make sure to add; File Server & DFS Replication server role. Click next. Then when in features click next. Check 'restart destination server automatically if required' and click install. 

2. Once the dfs1 machine starts again - navigate back to mgmt01-final. In the server manager right click dfs1-final. Then select, 'computer management.' In cpu management go to shared folders and create a share named 'dfs1' with the folder path of C:\dfs1. Then make sure to designate permissions allowing domain admins full access and others read-only.  

3. Repeat step 1 & 2 but for dfs2-final.Make sure to change anything involving the hostname to DFS2-final (Paths, Names, etc). 

4. Ensure these shares are accessible by logging in with a user on wks01 and trying to access through PowerShell with: \\dfs1-final\dfs1\ & \\dfs2-final\dfs2\. You shouldn't be able to because of the permissions! Now try with your AD named adm account and you should be able to echo some text files with PowerShell

5. Now to install roles and features onto mgmt01. For roles install: DFS Namespace & DFS Replication for file and storage services. Then for features: Install the DFS management tools feature (Remote Server Adm Tools --> Role Adm Tools --> File Services tools)

6. Once again add roles and features but this time to dfs1 & dfs2 (One at a time). DFS replication can be found under roles then -->File and Storage Services-->File and iSCSI Services--> DFS Replication. Add this to both DFS machines!!!.

7. Go to Server Manager on mgmt01 and navigate to File and Storage Services. In the panel make sure you are viewing servers, then right click on mgmt01 and select DFS management. Once the DFS Management panel opens - right click on namespaces and select 'New Namespace'. For the namespace server set it to mgmt01-final. Press next. Name the namespace; 'dfsshare'. Press Edit Settings and make sure to set shared folder permissions to: All users have read & write permissions. In the edit settings make sure the Local Path field says: C:\DFSRoots\dfsshare. Domain-Based name-space checked - press next. Now create the new namespace. If done correctly you will be able to select your new namespace in DFS Management. 

# How to create a Replicated Folder in your namespace: 
1. Under the new namespace previously created, right click on it and select 'new folder'. Name the folder appropriately, I named it: '1Puglife' Our groups name. 

2. For folder targets press add. Add the shares we created earlier, \\DFS1-FINAL\dfs1 & \\DFS2-Final\dfs2. Press 'ok'. 

3. An alert will appear instructing you to create a replication group to sync the target folders (\\DFS1-FINAL\dfs1 & \\DFS2-Final\dfs2). Press 'yes'. The replication wizard panel will appear, if the name is not: final.local\dfsshare\1PugLife change it. Under Replication Eligibility make sure both dfs1 and 2 are in the replication group. The primary member should be DFS1-final. Create the replication. To check if this worked correctly go to namespaces -->\\final.local.dfsshare-->1PugLife then select the replication tab. You should see both DFS1-final and DFS2-final.

# Firewall Alterations: 
1. Go to WKS1-final. Open the command prompt. To create a Group policy later to meet the project requirements (RDP between workstations) we have to open a firewall port. To do this run: netsh advfirewall firewall add rule name= "Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport=3389
2. The shell should respond with: 'ok'. 
3. Repeat steps 1 and 2 on WKS2-final.
This will benefit us later for the RDP requirement. 

# Creating Organizational Unit's: 
- On mgtm01 open search and type: Active Directory Users and Computers and select the app. Once it opens select the dropdown next to final.local. click on 'final.local' and right click in the panel t and navigate to new... Then select Organizational Unit. Name this: 'Workstations'. Go to Computers under final.local and right click on wks1 and select move. Move this workstation to the org unit you just created. Move wks2 in workstations as well.

With all of these changes applied, we can proceed to fulfilling the Group Policy Management RDP requirements. 

# GPM for RDP: 
1. Open Group Policy Management by searching for it in mgmt01-final
2. Right click on the Org unit previously made (Workstations), and select 'Create a GPO in this domain and link in here'. Name it "RDP Workstation Policy" and press ok. 
3. Now right click the RDP workstation policy previously made and select edit. 
4. Navigate to Computer Configuration --> Policies --> Administrative Templates --> Windows Components --> Remote Desktop Services --> Remote Desktop Session Host --> Connections
5. Right click on 'Allow users to connect remotely by using Remote Desktop Services' and select, 'edit'. 
6. Inside the new panel there are three different options with select bubbles next to them.  Select, 'Enabled'. Now press 'apply' and then 'ok'. 
7. Go to wks01-final and open cmd prompt. Run the command: gpupdate /force 
Then reboot the machine. Repeat this step on wks02-final. Now restart both workstations.
8. Ensure this worked by trying to RDP into WKS02-final from WKS01-final. We have now fulfilled RVTM # 9. The firewall alternations earlier on the workstations is paying off now.

# GPM for Corporate Wallpaper: 
Now to fulfill RVTM # 8 GPO Wallpaper
1. On mgmt01-final download a jpeg image. This will be your Corporate wallpaper. Name it 'Corporate1'. Save it to your file share AS A JPG. In this case: //final.local/dfsshare/1PugLife
2. Open active directory users and computers by searching for it on mgmt01-final. Construct a new organizational unit just like we did before - name it: 'Corporate Wallpaper'
3. Now we have to move mgmt01-final into the new OU we just made; 'corporate wallpaper'. Then add the 'Workstations' OU into the 'Corporate Wallpapers' OU. This still allows for RDP to be enabled between workstations but not mgmt01.
4. Next open group policy management editor on mgmt01-final. Right click on the Corporate Wallpaper OU just made. Select 'Create a GPO in this domain, Link it here'. Name it Corporate Wallpaper. Press ok.
5. We can edit the GPO by right clicking the Corporate wallpaper GPO and selecting edit. Navigate to User Configuration --> Policies --> Administrative Templates --> Desktop --> Desktop
6. Right click on 'Desktop Wallpaper' and click edit. On the bottom left under wallpaper name enter the path: \\final.local\dfsshare\1PugLife\Wallpaper.jpg
7. Make sure to set this to enabled before hitting apply then ok. 
8. We want this to apply to the computers we specified instead of the users. To do this navigate to Computer Configuration --> Policies --> Administrative Templates --> System --> Group Policy. Next right click on "Configure user Group Policy loopback processing mode" and click "Edit" Once the panel opens select 'enabled' and make sure the Mode is set to: Replace. Click apply then ok. 
9. Now navigate to MGMT01-final, wks01-final, wks02-final and on each box open up cmd prompt and run: gpupdate /force. Log off of the machines and log back in. You should see the corporate wallpaper for 1PugLife. 

# GPM for setting user home directories & Roaming Profiles: 
1. Go to server manager and open up file and storage shares. Make sure there are two folders named: Userprofiles and UserFolders. 
2. Edit the permissions so the correct users are being targeted. Everyone = Full Control. System = Full Control. Admins = Full control. Do this for both folders. 
3. Once done open Group Policy Management
4. Right click on the domain final.local and create a new gpo and link it here.
5. Edit it and click user configs --> Policies --> Windows Settings --> Folder Redirection --> Right-click AppData(Roaming and choose properties).
6. For the target field select: Create a folder for each user under the root path
7. set the root path to the share made earlier.
8. Go on each computer (mgmt,wks 1 & 2) and run: gpupdate /force
9. Now navigate to your network share where you should be able to view the different directories and roaming profiles. 
