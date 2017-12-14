![](http://community.cloudera.com/html/assets/cloudera-logo.png)
## Prerequisites ###
* Three node
* Disk space (min 40GB per node)
* Ubuntu 16.04
* Cloudera release (current 5.13.1)

1. Download binary file for installation Cloudera distribution from next [page](http://archive-primary.cloudera.com/cm5/installer/latest/)

2. Download **latest** release
```bash
cd /opt
wget http://archive-primary.cloudera.com/cm5/installer/latest/cloudera-manager-installer.bin
chmod +x cloudera-manager-installer.bin
./cloudera-manager-installer.bin
```
3. You will see next
![](https://i.imgur.com/JJVSZW9.jpg)

4. After this, you need to accept two times license agreements and wait until installation Cloudera managment finished and asked you to visit web page on port 7180
![](https://i.imgur.com/dNEtMmi.jpg)
