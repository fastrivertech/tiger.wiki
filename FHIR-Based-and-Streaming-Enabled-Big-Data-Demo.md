
### Demo Requires Three Packages
* frt-service-package-1.0.0-SNAPSHOT
* frt-stream-package-1.0.0-SNAPSHOT
* frt-spark-package-1.0.0-SNAPSHOT

### Amazon EC2 Image
* confluent-grafana: need t2.xlarge/100GB Disk <br>
* change host address after restart the EC2 instance
> * ksql
> * kafka
> * confluent-control-center

###  Node 1: local laptop
*   install and run: Tomcat and Derby
*   install and run: frt-service-package

### Node 2: confluent-grafana EC2 
*   install and run: Confluent (Kafka/KSQL), MySQL, and Grafana
*   install and run: frt-stream-package

### Node 3: local laptop
*   install and run: Cloudera
*   install and run: frt-spark-package 

### Optional Node 4: splice-machine EC2 
*   install and run: standard alone Splice Machine

### Data Flow<br>
  [frt-service ] (on **Node 1**) <br>
  -> **FhirTopic** <br>
  -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (on **Node 2**)<br>

  [frt-service ] (on **Node 1**) <br>
  -> **FhirTopic** <br>
  -> [ frt-fhir-ingestor -> Data Lake -> frt-fhir-analytics] (on **Node 3**) <br>
  -> **FhirDlTopic** <br>
  -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (on **Node 2**) <br>



