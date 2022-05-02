# Below is the requirements for the project, followed by a test video. Each video is proving that the requirements are met.

|Requirement #: | Description | Test | Video Link |
| ------------- | ----------- | ---- | ---------- |
| 1|Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.| 1| [Test Video](https://drive.google.com/file/d/1E26siiGvSW6Ytn0cvG48rBznicdC7DdJ/view?usp=sharing)  |
| 2|DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.| 2|[Test Video](https://drive.google.com/file/d/1kvtDShOgCfzDrsRrLSakba2GXzZtKnSz/view?usp=sharing)|
| 3|MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.	| 3| [Test Video](https://drive.google.com/file/d/1kvtDShOgCfzDrsRrLSakba2GXzZtKnSz/view?usp=sharing)  [Update](https://drive.google.com/file/d/1YejxNGbKpAHXGJQo6di6SjDkyQ187YcV/view?usp=sharing)|)|
| 4| Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util using an Ansible playbook.	  | 4| [Test Video](https://drive.google.com/file/d/1GobBHI2D0OwrCnkAzbxQ4rxOifSGfSwm/view?usp=sharing)|
| 5| MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems.	  | 5| [Test Video](https://drive.google.com/file/d/1dsorZdAbksH1tEclIlNiZ8vJwUnzWwuQ/view?usp=sharing) |
| 6| Create an AD security group called Linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).	  | 6| Content Cell  |
| 7| Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)	  | 7| [Test Video](https://drive.google.com/file/d/1vOTNuO4nxfxed54Xv1J5qrkQbBYiv-9q/view?usp=sharing)  |
| 8| Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.  | 8| [Test Video](https://drive.google.com/file/d/1eebuHQ2YgfiR3PLt63Ty3aFzuKVzJWfV/view?usp=sharing)|
| 9| Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.	  | 9| [Test Video](https://drive.google.com/file/d/1eebuHQ2YgfiR3PLt63Ty3aFzuKVzJWfV/view?usp=sharing)  |
| 10| Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.	 | 10| [Test Video](https://drive.google.com/file/d/1eebuHQ2YgfiR3PLt63Ty3aFzuKVzJWfV/view?usp=sharing) |
| 11| Use Ansible to install an apt-package.	 | 11| Content Cell |
| 12| Use Ansible to install a yum package.	 | 12| [Test Video](https://drive.google.com/file/d/1GobBHI2D0OwrCnkAzbxQ4rxOifSGfSwm/view?usp=sharing)|
| 13| Use Ansible to add a new Linux local user can be an SSH user or one with a password.	 | 13| Content Cell |
| 14| Use Ansible to add a new Windows domain user.	 | 14| Content Cell |