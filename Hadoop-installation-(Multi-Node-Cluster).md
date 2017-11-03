## Prerequisites ###
1. Install VirtualBox
https://www.virtualbox.org/wiki/Downloads

2. Prepare three instance (for example ubuntu 14.04 LTS) appropriate version you can find by urls below
http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-amd64.iso

3. Durring instance setup add secound adapter “Host-only Adapter” in Network
You can face with recognition second adapter to resolve this please read this [article](https://askubuntu.com/questions/778392/install-second-network-interface-on-virtualized-ubuntu-server)

![](https://i.imgur.com/yi80UB9.jpg)

4. Durring installation choose OpenSSH server” to have ssh access to instances

![](https://i.imgur.com/Hw0IrTF.jpg)

5. On all instances you need to setup hosts files with FQDN names to resolve local dns names on each node (as explained [here](https://github.com/DigitalOcean-User-Projects/Articles-and-Tutorials/blob/master/set_hostname_fqdn_on_ubuntu_centos.md#setting-the-fully-qualified-domain-name-fqdn)) and also remove this line **127.0.1.1<---->"node name"**

6. Disable firewall  
**sudo service ufw stop && sudo ufw disable**

7. Before starting of installing any applications or softwares, please  makes sure your list of packages from all repositories and PPA’s is up to date or if not update them by using this command:  
**apt-get update && apt-get dist-upgrade -y**

8. Install Oracle Java JDK 1.8  
**sudo add-apt-repository ppa:webupd8team/java**  
**sudo apt-get update**  
**sudo apt-get -y install oracle-java8-installer**  

9. Check Java configuration  
**java –version**  
![](https://i.imgur.com/0jCFHHY.jpg)  
**readlink -f /usr/bin/java | sed "s:bin/java::"**  
![](https://i.imgur.com/a4csrTh.jpg)  
Copy Java path (for example **JAVA_HOME="/usr/lib/jvm/java-8-oracle"**) into:  
**sudo vi /etc/environment**  

10. On the first node will be to generate a ssh key for password-less login between master and slave nodes  
#Generate a ssh key for **ubuntu** user  
**$ ssh-keygen -t rsa -P ""**  
#Authorize the key to enable password less ssh  
$ cat /home/ubuntu/.ssh/id_rsa.pub >> /home/ubuntu/.ssh/authorized_keys  
**$ chmod 600 /home/ubuntu/.ssh/authorized_keys**  
#Copy this key to node2 and node3 to enable password less ssh  
**$ ssh-copy-id -i ~/.ssh/id_rsa.pub node2**  
**$ ssh-copy-id -i ~/.ssh/id_rsa.pub node3**  
#Make sure you can do a password less ssh using following command.  
**$ ssh node2**  
**$ ssh node3**  

