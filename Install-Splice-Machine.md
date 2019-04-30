### Install Standalone Version Splice Machine
Refer to
https://github.com/splicemachine/spliceengine/blob/branch-2.7/platforms/std/docs/STD-installation.md

### Install Enterprise Edition Splice Machine
Refer to https://doc.splicemachine.com/onprem_install_intro.html <br>
Refer to https://github.com/splicemachine/spliceengine/blob/branch-2.7/platforms/cdh5.13.3/docs/CDH-installation.md

* Download <br>
https://s3.amazonaws.com/splice-releases/2.7.0.1905/cluster/parcel/cdh5.13.3/SPLICEMACHINE-2.7.0.1905.cdh5.13.3.p0.255-el6.parcel <br>
https://s3.amazonaws.com/splice-releases/2.7.0.1905/cluster/parcel/cdh5.13.3/SPLICEMACHINE-2.7.0.1905.cdh5.13.3.p0.255-el7.parcel <br>
https://s3.amazonaws.com/splice-releases/2.7.0.1905/cluster/parcel/cdh5.13.3/manifest.json <br>

* License key: 65548115-0155-c60e-b10c-000039ae56b0

* Copy it to VM
Execute scp -i tiger.pem C:\splice-machine\SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel ec2-user@host:~/software
* Execute sha1sum SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel | awk '{ print $1 }' > SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel.sha1
* Execute sudo chown cloudera-scm:cloudera-scm SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel
* Execute sudo chown cloudera-scm:cloudera-scm SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel.sha1
* Execute sudo cp them to /opt/cloudera/parcel-repo
* Execute sudo service cloudera-scm-server restart	

### Install Splice Machine Parcel
* Cloudera Manager > Hosts > Parcels > Configurations<br> 
Add https://s3.amazonaws.com/splice-releases/2.7.0.1843/cluster/parcel/cdh5.13.3/ to Remote Parcel Respostory URLs
* Download, Distribute and Activate on Parcels page
* Redeploy Client Changes
* Execute sudo service cloudera-scm-server restart

### Follow 
https://github.com/splicemachine/spliceengine/blob/branch-2.7/platforms/cdh5.13.3/docs/CDH-installation.md
* Stop Hadoop Services
* Configure Hadoop Services
* Configure and Restart Management Service
* Configure ZooKeeper
* Configure HDFS<br>
  Replication Factor = 1<br>
* Confgure YARN<br>
  Container Memory = 15 GiB<br>
  Container Memory Maximum = 15 GiB<br>
  Container Virtual CPU Cores = 9 <br>
  Container Virtual CPU Cores Maximum = 9 <br>
* Configure HBASE<br>
  Java Heap Size of HBse Master in Bytes = 2.5 GiB <br>
  Java Heap Size of HBase RegionServer in Bytes = 12 GiB <br>
* SKip Optional Configuration Modifications
* Deploy the Client Configuration
* Restart the Cluster
 
### Change Java to JDK 1.8 
*  Cloudera Manager > Hosts > Hosts Configuration > Java Home Directory = /usr/java/jdk1.8.0_191-amd64
*  Restart the Cluster

### Manual Copy SPARK2 
* Unzip SPARK2-2.2.0.cloudera4-1.cdh5.13.3.p0.603055.zip to SPARK2
* Copy SPARK2 to /opt/cloudera/parcels
*  Restart the Cluster

* Change HBase Web UI Port to 18087
* ZooKeeper Server Session Timeout to 120000













