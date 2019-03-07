
1) Download and Install QuickStarts for CDH 5.13 Virtual Box Platform
   https://www.cloudera.com/downloads/quickstart_vms/5-13.html

2) Download and Install Oracle VirtualBox 6.0.4 Windows Platform 
   https://www.virtualbox.org/wiki/Downloads

3) Load Cloudera Quickstart VM 5.13 from Oracle VirtualBox by Increasing 
   ** Memory to 8GB
   ** Number of CPU to 2 

4) Run Launch Cloudera Express on Desktop

5) Create FRT Fhir Patient Data Lake Root Folder
   hadoop fs -mkdir -r /user/cloudera/frt/datalake/fhir/patient

6) Access to Cloudera Manager 
   ** http://localhost:7180
   ** userId/password: cloudera/cloudera

7) Install Kafka