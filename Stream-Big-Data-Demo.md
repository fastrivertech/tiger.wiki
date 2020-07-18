
* Node 1: local laptop
  install and run: frt-service-package

* Node 2: confluent-grafana EC2 / ec2-54-202-179-213.us-west-2.compute.amazonaws.com 
  install and run: Confluent (Kafka/KSQL), MySQL, and Grafana
  install and run: frt-stream-demo-package 

* Node 3: local laptop
  install and run Cloudera, and frt-spark-package

* Node 4: splice-machine EC2 / ec2-54-202-187-87.us-west-2.compute.amazonaws.com
  install and run standard alone Splice Machine, and Tomcat

* Data Flow<br>
  [frt-service ] (on node 1) ->
  -> FhirTopic ->
  -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (on node 2)

  [frt-service ] (on node 1) -> 
  -> FhirTopic -> 
  -> [ frt-fhir-ingestor -> data lake -> frt-fhir-analytics] (on node 3) -> 
  -> FhirDlTopic -> 
  -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (on node 2)



