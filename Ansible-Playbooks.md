# **inventory.txt**

![Inventory.txt](https://i.postimg.cc/Wpw8xPbF/inventory.png)

# **Ansible Playbooks**

**Java.yml** 

-Here is our playbook that will install Java to anything within the Java group in our inventory.txt as long as it is a cent box because this is done through yum. 

-It will always download the latest version of Java.

-Can be run by typing `ansible-playbook -i inventory.txt roles/java.yml` as long as you are in the ansible directory

![java playbook](https://i.postimg.cc/9f0Y74Gy/java.png)

**git.yml**

-Here is our playbook that will install git to anything within the git group in our inventory.txt aswell as being a ubuntu box due to this being done through apt.

-This Will always download the latest version of git.

-Has to become sudo in order to do this as seen with `become: True`

-Can be run by typing `ansible-playbook -i inventory.txt roles/git.yml` as long as you are in the ansible directory

![git playbook](https://i.postimg.cc/Pxfy5pPG/Screenshot-2022-05-01-204518.png)

**Linux User Playbook**

- This playbook creates a new ssh user for any of the boxes in our centos group.

- This is done through the ansible.builtin.user method which allows you to create a new user through ansible.

- Each user has a unique uid so that needs to be changed for each use, in the case Joe has a uid of 1043

- This adds the user to the wheel group allowing them access to sudo

- The password needs to be encrypted as Ansible does not allow you to create new linux users if the password as not been encrypted

     - We encrypted the password by first installing whois by running `apt install whois`
     - Once whois is installed we ran the command `mkpasswd --method=sha-512` which then asked for the password we would like to encrypt before encrypting it and giving us the newly encrypted password.

     - Lastly you put this encrypted password into the password: field in the playbook which will make the decrypted version of the password be the real password for the new account made.

- It then creates a home directory for the new user with the `createhome:` field being set to yes and the home field being set to `home: /home/(user)`

- This is run with the `ansible-playbook -i inventory.txt roles/user.txt` command

![Linux User playbook](https://i.postimg.cc/fLTnXf8B/Linux-User.png)

**Windows User Playbook**

- This playbook is user to create a new windows user and connects directly to dc01 in order to add it to the AD.

- This is done with the `win_domain_user:` method 

- `upn:` or user principle name is where you essentially put the new users username followed by your domain.

- Unlike with linux you are able to directly set the password for windows.

- This playbook adds the new User to the Users group but you can change it to anything including the Domain Admins group.

- Also allows you to set a name, firstname, and lastname for the user

- This is run with the command `ansible-playbook -i inventory.txt roles/winuser.yml -u Administrator --ask-pass`

![Windows User playbook](https://i.postimg.cc/TwHSbML3/winuser.png)
