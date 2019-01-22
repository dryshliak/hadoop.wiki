![](https://cdn-images-1.medium.com/max/1600/1*OfFc2YQJh8c5uBtcL10Gxw.jpeg)
## Prerequisites ###
* Three node (min 1 Gb per node)
* Disk space (min 30GB per node)
* Ubuntu 16.04
* Kafka 2.12-2.1.0
* Java 8
* SSH access

1. Install VirtualBox
https://www.virtualbox.org/wiki/Downloads

2. Prepare three instances (for example Ubuntu 14.04 LTS) appropriate version you can find by below URL  
http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-amd64.iso  
http://releases.ubuntu.com/16.04/ubuntu-16.04.5-server-amd64.iso

3. During instance preparing add second adapter “Host-only Adapter” in the Network setting.
You can face with recognition second adapter, to resolve this please read this [article](https://askubuntu.com/questions/778392/install-second-network-interface-on-virtualized-ubuntu-server)

![](https://i.imgur.com/yi80UB9.jpg)

4. Choose "OpenSSH server” to have ssh access to instance

![](https://i.imgur.com/Hw0IrTF.jpg)

5. On all instances you need to setup hosts files with FQDN names to resolve local DNS names on each node (as explained [here](https://github.com/DigitalOcean-User-Projects/Articles-and-Tutorials/blob/master/set_hostname_fqdn_on_ubuntu_centos.md#setting-the-fully-qualified-domain-name-fqdn)) and also remove this line **127.0.1.1<---->"node name"**

6. Disable firewall
```bash
sudo service ufw stop && sudo ufw disable
```

7. Before starting of installing any applications or software, please  makes sure your list of packages from all repositories and PPA’s is up to date or if not update them by using this command:
```bash
sudo apt-get update && sudo apt-get dist-upgrade -y
```