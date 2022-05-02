All of the networking configurations were immediately performed, directly after logging on the first time and setting a new password.

Below are the networking configurations for the DFS 1 & 2 machines: 
All these can be set using: 'sconfig'
# Networking
- DNS Hostname: dfs1-final (dfs2 for the second machine)
- Domain: final.local (Select domain, not workgroup)
- IP Address: 172.16.1.80 (.81 for the second machine, so: 172.16.1.81) (static IP's)
- Default Gateway: 172.16.1.2
- DNS Server: 172.16.1.12 & Alternate DNS Server: 172.16.1.13

Once done setting these network addresses and what not, you will restart the boxes. To ensure they are correctly added to the domain, navigate to mgmt01 and under all servers in server manager, select manage. Then select add server. Once the add server window shows up type in each dfs hostname, searching for both and adding them to the servers. This means they are in the domain as well. 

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
