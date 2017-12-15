![](http://community.cloudera.com/html/assets/cloudera-logo.png)  
<p align="center">
  <b>Some Links:</b><br>
  <a href="#">Link 1</a> |
  <a href="#">Link 2</a> |
  <a href="#">Link 3</a>
  <br><br>
  <img src="http://s.4cdn.org/image/title/105.gif">
</p>
This tutorial feature how to install a Hadoop Multi-Node Cluster using automated installation of Cloudera Manager and CDH through an installation wizard.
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

7. After this, you need to accept two times license agreements and wait until installation Cloudera managment finished and asked you to visit web page on port 7180
![](https://i.imgur.com/dNEtMmi.jpg)

8. Go to **hostname:7180**, default login and password **admin/admin**
![](https://i.imgur.com/lh2GiC1.jpg)

9. Choice appropriate license for your purpose (recommend Cloudera Enterprise)
![](https://i.imgur.com/9jfeZ4o.jpg)

10. Enter all FQDN node name which you want to see in cluster (include tho)
