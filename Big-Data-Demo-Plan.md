
* Node 1: local laptop
  install and run: frt-service-package

* Node 2: confluent-grafana EC2 / ec2-54-202-179-213.us-west-2.compute.amazonaws.com 
  install and run: Confluent (Kafka/KSQL), MySQL, and Grafana
  install and run: frt-stream-package 

* Node 3: splice-machine EC2 / ec2-54-202-187-87.us-west-2.compute.amazonaws.com
  install and run standard alone Splice Machine, and Tomcat

* Node 4: local laptop
  install and run Cloudera, and frt-spark-package

* Data flow
  [frt-service ] (on node 1) -> FhirTopic -> [Confluent Kafka -> KSQL -> MySQL -> Grafana UI] (no node 2)




