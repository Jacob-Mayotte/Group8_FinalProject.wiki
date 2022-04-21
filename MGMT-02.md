MGMT02

Server Manager 2

IP Address: 172.16.1.3

Subnet: 255.255.255.0

Default Gateway: 172.16.1.2

DNS: 172.16.1.12

Hostname: mgmt02-final


-----------------------------------
Guide to connecting with other systems

**(Linux)**

![image](https://user-images.githubusercontent.com/70865313/164356935-c01ac4f4-63e2-41a4-b174-75887bd67adc.png)


1. To first enable SSH from MGMT02 to the desired devicecreate a private key on MGMT02 with the `ssh-keygen` command

2. Make sure that you create a sudo user on the system that you are connecting to with the same name and password as the one you made on MGMT02 (deployer) 

3. Create the exact same file in sudoers.d that you made for MGMT02 in the new system ` deployer      ALL=(ALL)      NOPASSWD: ALL`

4. From MGMT02 share the private key with the 'ssh-copy-id' command and follow it with the device you are sending it to + the domain 
ex.) `ssh-copy-id util-final.final.local`

5. Now you should be able to ssh into the new device from MGMT02

6. To connect with ansible add the name of the targeted system to your inventory.txt file

**(Windows)**

![image](https://user-images.githubusercontent.com/70865313/164356672-9816946b-c4f7-4858-8d60-1cd91352a332.png)


1. First check if you have the OpenSSH service already running on the windows system, if not run these commands to install and enable it
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

`Set-Service -Name sshd -StartupType 'Automatic'`

2. Now send the key with the `ssh-copy-id` command

3. Now that the service is enabled you should be able to SSH into the system from mgmt02

4. To add this to ansible you will open inventory.txt and create a new group named windows, do this by putting the word windows between []. ex. [windows]

5. Then put the system name under that group header.

6. Follow that with the line ansible_shell_type = powershell, this will make it so ansible goes to powershell instead of command line.