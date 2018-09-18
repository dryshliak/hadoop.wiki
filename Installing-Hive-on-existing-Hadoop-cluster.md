![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Apache_Hive_logo.svg/200px-Apache_Hive_logo.svg.png)
## Requirements ###
* Existing Hadoop cluster
* Hive release
* MySQL

1. Please choice node where installed fewer hadoop services
  
2. Release you can download from Apache site http://www.apache.org/dyn/closer.cgi/hive/
```bash
cd /home/ubuntu
wget http://apache.ip-connect.vn.ua/hive/hive-2.3.3/apache-hive-2.3.3-bin.tar.gz
tar xvzf apache-hive-2.3.3-bin.tar.gz
mv apache-hive-2.3.3-bin hive
```
3. Setup Hive Environment  
```bash
#run 
sudo su
echo 'HIVE_HOME=/home/ubuntu/hive' >> /etc/environment
echo 'HIVE_CONF_DIR=/home/ubuntu/hive/conf' >> /etc/environment
echo 'export PATH=/home/ubuntu/hive/bin:$PATH' >> /etc/bash.bashrc
echo 'export CLASSPATH=$CLASSPATH:/home/ubuntu/hadoop/lib/*:.' >> /etc/bash.bashrc
echo 'export CLASSPATH=$CLASSPATH:/home/ubuntu/hive/lib/*:.' >> /etc/bash.bashrc
exit
```

4. To check environment variable please relogin and try below
```bash
echo $HIVE_HOME
echo $HIVE_CONF_DIR
```

5. Modidy hive-env.sh file
```bash
cp ~/hive/conf/hive-env.sh.template ~/hive/conf/hive-env.sh
chmod +x ~/hive/conf/hive-env.sh
vi ~/hive/conf/hive-env.sh
```
add below lines at the end of hive-env.sh file  
```bash
echo 'export HADOOP_HOME=/home/ubuntu/hadoop' >> ~/hive/conf/hive-env.sh
echo 'export HIVE_CONF_DIR=/home/ubuntu/hive/conf' >> ~/hive/conf/hive-env.sh
```

6. Installing MySQL database for Hive metastore and mysql java connector. During installation it will ask you to set database user “root” password. Set it and note it down
![](https://i.imgur.com/b9AQBV8.jpg)
```bash
sudo apt-get install mysql-server -y
sudo apt-get install libmysql-java
```

7. Create link or copy MySQL java connector in Hive library folder
```bash
cp /usr/share/java/mysql-connector-java.jar /home/ubuntu/hive/lib
```

8. Starting MySQL service
```bash
sudo service mysql start
sudo service mysql status
```

9. Connect to MySQL and create metastore database for Hive
```bash
mysql -u root -p<password>
mysql> CREATE DATABASE metastore;
mysql> USE metastore;
mysql> SOURCE /home/ubuntu/hive/scripts/metastore/upgrade/mysql/hive-schema-2.3.0.mysql.sql
mysql> CREATE USER 'hive'@localhost IDENTIFIED BY '<hive password>'
mysql> GRANT all on *.* to 'hive'@localhost;
mysql> flush privileges;
```

10. Add/update below lines in hive-default.xml file. Please note that these properties may already exist in that case you should delete those properties and add this one. Or else you may get an error.  
**Very important: Don't forget to replace symbols *** at "javax.jdo.option.ConnectionPassword" property to the appropriate password for hive user which you have set before**  

```bash
cp ~/hive/conf/hive-default.xml.template ~/hive/conf/hive-site.xml
vi ~/hive/conf/hive-site.xml
```
```xml
  <property>
    <name>hive.exec.local.scratchdir</name>
    <value>/tmp/hive_temp</value>
    <description>Local scratch space for Hive jobs</description>
  </property>
  <property>
    <name>hive.execution.engine</name>
    <value>mr</value>
    <description>
      Expects one of [mr, tez, spark].
      Chooses execution engine. Options are: mr (Map reduce, default)</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:mysql://localhost/metastore?createDatabaseIfNotExist=true&amp;useSSL=false</value>
    <description>metadata is stored in a MySQL server</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionDriverName</name>
    <value>com.mysql.jdbc.Driver</value>
    <description>Driver class name for a JDBC metastore</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionUserName</name>
    <value>hive</value>
    <description>Username to use against metastore database</description>
  </property>
  <property>
    <name>javax.jdo.option.ConnectionPassword</name>
    <value>***</value>
    <description>password to use against metastore database</description>
  </property>
  <property>
    <name>hive.exec.scratchdir</name>
    <value>/tmp/hive_tmp</value>
    <description>HDFS root scratch dir for Hive jobs which gets created with write all (733) permission</description>
  </property>
```

11. Create Hive database directore on HDFS
```bash
hdfs dfs -mkdir /user/
hdfs dfs -mkdir /user/hive
hdfs dfs -mkdir /user/hive/warehouse
hdfs dfs -mkdir /tmp
hdfs dfs -chmod g+w /user/hive/warehouse
hdfs dfs -chmod g+w /tmp
```

12. Now run hive command and you should see "hive>" prompt.
```bash
hive
hive>show tables;
```

13. Run Metastore and Hive as daemons
```bash
mkdir $HIVE_HOME/logs
hive --service metastore --hiveconf hive.log.dir=$HIVE_HOME/logs --hiveconf hive.log.file=metastore.log >/dev/null 2>&1 &
hive --service hiveserver2 --hiveconf hive.log.dir=$HIVE_HOME/logs --hiveconf hive.log.file=hs2.log >/dev/null 2>&1 &
```

14. On node where you are running hive service add below property in core-site.xml  
**$user_name** - specify the username to have access to hive beeline command line  
```xml
<property>
     <name>hadoop.proxyuser.$user_name.hosts</name>
     <value>*</value>
</property>
<property>
     <name>hadoop.proxyuser.$user_name.groups</name>
     <value>*</value>
</property>
```

14. Connect to Hive through Beeline
```bash
beeline -u jdbc:hive2://localhost:10000/default -n hive
```

15. In beeline terminal type
```bash
0: jdbc:hive2://localhost:10000/default>
0: jdbc:hive2://localhost:10000/default> show tables;
```
![](https://i.imgur.com/Jg9JOe0.jpg)

16. Web UI for HiveServer2
A Web User Interface (UI) provides configuration, logging, metrics and active session information. The Web UI is available at port 10002 (127.0.0.1:10002) by default.  
![](https://cwiki.apache.org/confluence/download/attachments/30758712/hs2-webui.png?version=1&modificationDate=1452895731000&api=v2)

## Resources ##
https://cwiki.apache.org/confluence/display/Hive/Setting+up+HiveServer2
https://cwiki.apache.org/confluence/display/Hive/HiveServer2+Clients#HiveServer2Clients-Beeline–CommandLineShell

