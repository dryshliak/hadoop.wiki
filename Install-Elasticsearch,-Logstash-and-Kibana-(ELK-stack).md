
* Three node (min 1 Gb per node)
* Disk space (min 30GB per node)
* Ubuntu 16.04
* Elasticsearch 6.6.0 (latest)
* Java 8
* SSH access
* Install VirtualBox https://www.virtualbox.org/wiki/Downloads

Prepare three instances appropriate version you can find by below URL
http://releases.ubuntu.com/16.04/ubuntu-16.04.5-server-amd64.iso

During instance preparing add second adapter “Host-only Adapter” in the Network setting. You can face with recognition second adapter, to resolve this please read this article



Choose "OpenSSH server” to have ssh access to instance


On all instances you need to setup hosts files with FQDN names to resolve local DNS names on each node (as explained here) and also remove this line 127.0.1.1<---->"node name"


Before starting of installing any applications or software, please makes sure your list of packages from all repositories and PPA’s is up to date or if not update them by using this command:
sudo apt-get update && sudo apt-get dist-upgrade -y
Install Java