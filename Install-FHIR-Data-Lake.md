1) Download and Install QuickStarts for CDH 5.13 Virtual Box Platform
   https://www.cloudera.com/downloads/quickstart_vms/5-13.html

2) Download and Install Oracle VirtualBox 6.0.4 Windows Platform 
   https://www.virtualbox.org/wiki/Downloads

3) Load Cloudera Quickstart VM 5.13 from Oracle VirtualBox by Increasing 
   * Memory to 8GB
   * Number of CPU to 2 

4) Run Launch Cloudera Express on Desktop (not required)

5) Create FRT Fhir Patient Data Lake Root Folder
   * disable safemode: sudo -u hdfs hdfs dfsadmin -safemode leave
   * hadoop fs -mkdir -p /user/cloudera/frt/datalake/fhir/patient

6) Access to Cloudera Manager 
   * http://localhost:7180
   * userId/password: cloudera/cloudera

7) Upgrade to CDH 5.13.0-1.CHD5.13.0.p0.29  (not required)
   * Download and activate from Hosts/Parcels/ of Cloudera Manager
   * Restart Service
 
8) Disable Services Unneeded (not required)
   * Deactivate Hue/Impala/Key-Value Store/Oozie/Solr/Sqoop1/Sqoop2  
   * Keep Hbase/HDFS/Hive/Spark/Yarn/Zookeeper active
 
9) Install Kafka from the command line
   * Refer to the section of Installing or Upgrading Kafka from a Parcel: (not required)
     https://www.cloudera.com/documentation/kafka/latest/topics/kafka_installing.html
   * sudo yum clean all (not required)
   * sudo yum install kafka (0:0.10.2+kafka2.2.0-1.2.2.0.p0.92.el6)
   * sudo yum install kafka-server
   * sudo service kafka-server start/stop
   * configuration under /etc/kafka/conf/server.properties
   * reset default port 9092 and broker.id = 0
   * resset listeners=PLAINTEXT:192.168.56.103:9092 
   * restart kafka-server
   * default installation folder /usr/lib/kafka
   * default data under /var/lib/kafka
   * default binaries under /usr/bin   
   * default logs under /var/log/kafka
   * default spark configuration under /etc/spark
   * default spark installation under /usr/lib/spark

10) Install Kafka from Parcel (Optional)
    * Refer to the section of Installing or Upgrading Kafka from a Parcel:
      https://www.cloudera.com/documentation/kafka/latest/topics/kafka_installing.html
    * Add Remote Parcel Repository URL:http://archive.cloudera.com/kafka/parcels/3.0.0/

11)  Access Between VirtualBox and Host
     * Set Adapter 1 NAT 
     * Set Adpater 2 Host-only Adapter

12)  Create Shared Folder between VirtualBox and Host
     * create a shared folder from Oracle VM VirtualBox Manager/Settings/Shared Folders 
       with Folder Name = 'shared' and enabled Auto-mount and Make permanent
     * run command on VM: 
       sudo mount -t vboxsf /home/cloudera/shared shared

         
