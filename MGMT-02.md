MGMT02

Server Manager 2

IP Address: 172.16.1.3

Subnet: 255.255.255.0

Default Gateway: 172.16.1.2

DNS: 172.16.1.12

Hostname: mgmt02-final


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


**Connecting Other Systems (Linux)**


1. First create a private key on MGMT02 with the `ssh-keygen` command

2. Make sure that you create a sudo user on the system that you are connecting to with the same name and password as the one you made on MGMT02 (deployer) 

3. Create the exact same file in sudoers.d that you made for MGMT02 in the new system ` deployer      ALL=(ALL)      NOPASSWD: ALL`

4. From MGMT02 share the private key with the 'ssh-copy-id' command and follow it with the device you are sending it to + the domain 
ex.) `ssh-copy-id util-final.final.local`