 <p align="center">
  <img src="http://community.cloudera.com/html/assets/cloudera-logo.png">
</p>  

**This tutorial feature how to install a Hadoop Multi-Node Cluster using automated installation of Cloudera Manager and CDH through an installation wizard.**  

## Prerequisites ###
* Three node
* Disk space (min 40GB per node)
* Ubuntu 16.04
* Cloudera release (current 5.13.1)
* sudo or root access on all computer in cluster
* ssh server and client
* Configuring SSH access.
* Enable NTP
* Check DNS
* Disable IPTables

1. Before starting of installing any applications or software, please  makes sure your list of packages from all repositories and PPA’s is up to date or if not update them by using this command:
```bash
sudo apt-get update && sudo apt-get dist-upgrade -y
```

2. Disable firewall
```bash
sudo service ufw stop && sudo ufw disable
```

3. Configure NTP clients
```bash
sudo apt-get install ntp -y
sudo /etc/init.d/ntp stop && sudo ntpdate pool.ntp.org && sudo /etc/init.d/ntp start
```

4. Select binary file for installation Cloudera distribution from next [page](http://archive-primary.cloudera.com/cm5/installer/latest/)

5. Download **latest** release
```bash
cd /opt
wget http://archive-primary.cloudera.com/cm5/installer/latest/cloudera-manager-installer.bin
chmod +x cloudera-manager-installer.bin
./cloudera-manager-installer.bin
```
6. You will see next
![](https://i.imgur.com/JJVSZW9.jpg)

7. After this, you need to accept two times license agreements and wait until installation Cloudera managment finished and asked you to visit a web page on port 7180.  
**Note:** To know how passes process of installation Cloudera manager please run: sudo tail -f /var/log/cloudera-manager-installer/*
![](https://i.imgur.com/dNEtMmi.jpg)

8. Go to **hostname:7180**, default login and password **admin/admin**
![](https://i.imgur.com/lh2GiC1.jpg)

9. Choice appropriate license for your purpose (recommend Cloudera Enterprise)
![](https://i.imgur.com/9jfeZ4o.jpg)

10. Enter all **FQDN** node name which you want to add to the cluster (instance with Cloudera manager also include)
![](https://i.imgur.com/TbIgqAj.jpg)

11. By default, Cloudera manager takes the latest parcel
![](https://i.imgur.com/HDubp5D.jpg)
**Note:** If want to install earlier version click "More Options" and add manually remote parser
![](https://i.imgur.com/1JIg8IA.jpg)
and it will be available for choice
![](https://i.imgur.com/2wfA3FD.jpg)

12. Select to install "Install Oracle Java SE Development Kit (JDK)"
![](https://i.imgur.com/DsHOqiW.jpg)

13. Skip sing mode installation
![](https://i.imgur.com/ZKVzEKC.jpg)

14. Choice appropriate type of connection to nodes 
![](https://i.imgur.com/oAOQSZa.jpg)

15. Process of installation Cloudera agents on nodes
![](https://i.imgur.com/TKNU8PD.jpg)

16. Downloading and installing parcel on nodes
![](https://i.imgur.com/J7NLr5A.jpg)


<img src="https://camo.githubusercontent.com/..." data-canonical-src="https://i.imgur.com/J7NLr5A.jpg" width="200" height="400" />