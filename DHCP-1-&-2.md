Below are the configurations that were employed for both DHCP machines. 

# Networking
- Hostname: dhcp01-final, dhcp02-final
- Domain: final.local
- IP Address: 172.16.1.10 (DHCP01),172.16.1.11 (DHCP02)
- Default Gateway: 172.16.1.2
- DNS Server: 172.16.1.12
- Alternate DNS Serve: 172.16.1.13

Once the boxes are networked correctly and pings are working as expected install the DHCP service! 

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