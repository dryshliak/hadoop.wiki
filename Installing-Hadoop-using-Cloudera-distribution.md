 <p align="center">
  <img src="http://community.cloudera.com/html/assets/cloudera-logo.png">
</p>  

**This tutorial feature how to install a Hadoop Multi-Node Cluster using automated installation of Cloudera Manager and CDH through an installation wizard.**  

## Prerequisites ###
* Three node
* Disk space (min 40GB per node)
* Ubuntu 16.04
* Cloudera release (current 5.14.2)
* Sudo or root access on all computer in cluster
* Ssh server and client
* Configuring SSH access.
* Enable NTP
* FQDN names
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
4. Disable Transparent Huge Pages
```bash
sudo su
echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

5. Setup Swappiness
```bash
sudo su
echo 'vm.swappiness = 10' >> /etc/sysctl.conf
```

6. Select binary file for installation Cloudera distribution from next [page](http://archive-primary.cloudera.com/cm5/installer/latest/)

7. Download **latest** release
```bash
cd /opt
wget http://archive-primary.cloudera.com/cm5/installer/latest/cloudera-manager-installer.bin
chmod +x cloudera-manager-installer.bin
./cloudera-manager-installer.bin
```
8. You will see next
![](https://i.imgur.com/JJVSZW9.jpg)

9. After this, you need to accept two times license agreements and wait until installation Cloudera managment finished and asked you to visit a web page on port 7180.  
**Note:** To know how passes process of installation Cloudera manager please run: sudo tail -f /var/log/cloudera-manager-installer/*
![](https://i.imgur.com/dNEtMmi.jpg)

10. Go to **hostname:7180**, default login and password **admin/admin**
![](https://i.imgur.com/lh2GiC1.jpg)

11. Choice appropriate license for your purpose (recommend Cloudera Enterprise)
![](https://i.imgur.com/9jfeZ4o.jpg)

12. Enter all **FQDN** node name which you want to add to the cluster (instance with Cloudera manager also include)
![](https://i.imgur.com/TbIgqAj.jpg)

13. By default, Cloudera manager takes the latest parcel
![](https://i.imgur.com/HDubp5D.jpg)
**Note:** If want to install earlier version click "More Options" and add manually remote parser
![](https://i.imgur.com/1JIg8IA.jpg)
and it will be available for choice
![](https://i.imgur.com/2wfA3FD.jpg)

14. Select to install "Install Oracle Java SE Development Kit (JDK)"
![](https://i.imgur.com/DsHOqiW.jpg)

15. Skip sing mode installation
![](https://i.imgur.com/ZKVzEKC.jpg)

16. Choice appropriate type of connection to nodes 
![](https://i.imgur.com/oAOQSZa.jpg)

17. Process of installation Cloudera agents on nodes
![](https://i.imgur.com/TKNU8PD.jpg)

18. Downloading and installing parcel on nodes
![](https://i.imgur.com/J7NLr5A.jpg)

19. Inspect hosts
![](https://i.imgur.com/xawrEsz.jpg)

20. Choice **Custome service** and select next items:
* HDFS
* YARN
* ZooKeeper
* Spark
* Hive
* Oozie
* Impala
![](https://i.imgur.com/6XrjGSu.jpg)

21. Distribute service between hosts and divide the roles evenly

22. Database setup, Cloudera manager takes care of you, you just need to click **Test connection->Continue**
![](https://i.imgur.com/nyy2QPy.jpg)

23. Finish setup cluster
![](https://i.imgur.com/K4O3plM.jpg)

