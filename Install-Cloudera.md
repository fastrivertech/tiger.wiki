
### Refer 
https://www.cloudera.com/documentation/enterprise/5-14-x/topics/cm_ig_non_production.html#run-cms-installer

### Create EC2 VM Instance
* Choose Red Hat Enterprise Linux 7.5 (HVM) 
* Choose c4.4xlarge 16 vCPUs and 30 GiB Memory 100 Gib Storage

### Install JDK 8u191+
* PuttY connect to EC2 VM console
* Create /home/ec2-user/software
* Copy jdk installation file from window to EC2 VM<br> 
  Execute scp -i tiger.pem ..\splice-machine\jdk-8u191-linux-x64.rpm ec2-user@host:~/software
* Execute sudo rpm -ivh jdk-8u191-linux-x64.rpm	
* Edit .bash_profile JAVA_HOME=/usr/java/jdk1.8.0_191-amd64<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;export JAVA_HOME

### Settings
* Execute sudo passwd ec2-user admin
* Excute sudo vi /etc/selinux/config<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;SELINUX=disabled
* Reboot
* Execute getenforce<br>
&emsp;Return 'Disabled' 

### Install Python 2.6/2.7
* Python 2.7 installed by default
* Copy epel-release-latest-7.noarch from windows to EC2 VM<br>
  Execute scp -i tiger.pem ..\splice-machine\epel-release-latest-7.noarch.rpm ec2-user@host:~/software
* Execute sudo rpm -ivh epel-release-latest-7.noarch.rpm	
* Execute sudo yum install python-psycopg2

### Download Cloudera 5.13.3 Installer
* Execute sudo yum install wget
* Execute sudo wget https://archive.cloudera.com/cm5/installer/5.13.3/cloudera-manager-installer.bin
* Execute sudo chmod u+x cloudera-manager-installer.bin

### Install Cloudera 5.13.3
* Execute sudo ./cloudera-manager-installer.bin
* Execute sudo tail -f /var/log/cloudera-scm-server/cloudera-scm-server.log

### Launch Cloudera Manager
* http://host:7180 w user/passwd =  admin/admin
* Use public DNS to search for hostnames and IP addresses from Specify hosts page
* Click <b><i>More Options</i></b> from Choose Method on Select Repository page
* Enter https://archive.cloudera.com/cdh5/parcels/5.13.3/ to Remote Parcel Repository URLS on Parcel Repository Settings page
* Choose CHD-5.13.3-1.cdh5.13.3.p02 version
* Do not select Enable Single User Mode on Single User Mode page
* Enter ec2-user in Another User entry on Enter Login Credentials page
* Select All hosts accepts same private key
* Enter tiger.ppk in Private Key File entry
* Select Custom Services on Select Services page<br>
&emsp;HBase, HDFS, Hive, YARN, and ZooKeeper
* Select HBase REST Server and Activity Monitor on Assign Roles page
* Select PostgreSQL database on Setup Database page

### Change Replication
* Cloudera Manager -> HDFS -> Configuration -> Replication -> Replication Factor -> 1
* Execute sudo -u hdfs hadoop fs -setrep -R -w 1 -R /
* Execute sudo service cloudera-scm-server restart

### Increase Java Heap Size of NameNode and Secondary NameNode
* Cloudera Manager -> HDFS -> Configuration -> NameNode/SecondaryNameNode -> Java Heap Size = 4 GiB
* Execute sudo service cloudera-scm-server restart

### Install Spark 2 (2.2 Release)
* Execute scp -i tiger.pem ..\splice-machine\SPARK2-2.2.0.cloudera4-1.cdh5.13.3.p0.603055-el7.parcel{.sha1} ec2-user@host:~/software				
* Execute cp them to /opt/cloudera/csd
* Execute sudo chown cloudera-scm:cloudera-scm SPARK2-2.2.0.cloudera4-1.cdh5.13.3.p0.603055-el7.parcel{.sha1}
* Execute sudo service cloudera-scm-server restart
* Add Spark2 service<br>
&emsp;Cloudera Manager -> Cluster1 -> Add Service -> Spark on YARN -> HDFS














