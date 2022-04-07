MGMT01

Server Manager

IP Address: 172.16.1.14

Subnet: 255.255.255.0

Default Gateway: 172.16.1.2

DNS: 172.16.1.12

Hostname: mgmt01-final


**Server Manager:**

1. Once you log in to the server manager open command prompt and run sconfig

2. From here set your IP to 172.16.1.14, Subnet to 255.255.255.0, Default Gateway to 172.16.1.2, and DNS to 172.16.1.12 (setting your dns to this is very important)

3. Set hostname updates to manual, join the final.local domain, and lastly change hostname to mgmt01-final

4. Log in as a domain user

5. Open the server manager application and click AD Add Roles and Features.

6. From here add the "AD DS and AD LDS Tools", "DHCP Server Tools", "DNS Server Tools", and "File Services Tools" features.

7. Lastely add the dc01-final server to the list of managed servers.


Domain Users

1. Open the Active Directory Users and Computers application

2. click on users and right click and create a new user

3. create a normal user and one that you are going to make into an admin user

4. Add the admin user to he domain Admins Group


DNS Records

1. open the DNS application

2. go to forward lookup zones under your domain and add a new A record for fw01-final, dc01-final, wks01-final, dc02-final, and wks02-final.


