MGMT02

Server Manager 2

IP Address: 172.16.1.3

Subnet: 255.255.255.0

Default Gateway: 172.16.1.2

DNS: 172.16.1.12

Hostname: mgmt02-final


# **Server Manager/Ansible (MGMT02)**

1. Once logged in create a new sudo user (in our case it is deployer)

2. Create a netplan to configure the server 

(Here is ours)

![image](https://user-images.githubusercontent.com/70865313/164354003-fec06b8c-e31d-4081-bfd8-cbd7afa0f14d.png)

3. Now that you have an IP added the server to DNS in your MGMT01

4. Install Ansible with this command `sudo apt install ansible sshpass python3-paramiko`