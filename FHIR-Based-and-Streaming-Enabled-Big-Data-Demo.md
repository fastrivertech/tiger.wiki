
The demo requires three packages:
* frt-service-package-1.0.0-SNAPSHOT
* frt-stream-package-1.0.0-SNAPSHOT
* frt-spark-package-1.0.0-SNAPSHOT

###  Node 1: local laptop
  install and run: frt-service-package <br>

### Node 2: confluent-grafana EC2 
  install and run: Confluent (Kafka/KSQL), MySQL, and Grafana <br>
  install and run: frt-stream-package <br> 

### Node 3: local laptop
  install and run: Cloudera <br>
  install and run: frt-spark-package <br>

### Optional Node 4: splice-machine EC2 
  install and run standard alone Splice Machine, and Tomcat

### Data Flow<br>
  [frt-service ] (on node 1) <br>
  -> **FhirTopic** <br>
  -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (on node 2)<br>

  [frt-service ] (on node 1) <br>
  -> **FhirTopic** <br>
  -> [ frt-fhir-ingestor -> Data Lake -> frt-fhir-analytics] (on node 3) <br>
  -> **FhirDlTopic** <br>
  -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (on node 2) <br>



