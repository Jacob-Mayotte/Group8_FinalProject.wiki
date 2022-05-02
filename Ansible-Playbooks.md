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

![Linux User playbook](https://i.postimg.cc/fLTnXf8B/Linux-User.png)

![Windows User playbook](https://i.postimg.cc/TwHSbML3/winuser.png)
