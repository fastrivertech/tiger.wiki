
### Setup Apache Kafka 
* Download Apache Kafka 2.12-2.1.0 from https://kafka.apache.org/downloads
* Install (unzip) to C:\apache\kafka\kafka_2.12-2.1.0
* Setup the environment variables: Run tiger\env.bat

### Start and Stop Kafka Broker
* tiger\frt-stream\scripts\start.bat
* tiger\frt-stream\scripts\stop.bat

### Create FhirTopic and FhirDiscoveryTopic
* tiger\frt-stream\scripts\create-topic.bat
* tiger\frt-stream\scripts\create-discovery-topic.bat

### Start Fhir Discovery
* tiger\frt-stream\discovery.bat
* tiger\frt-stream\scripts\read-discovery-metrics.bat

### Delete FhirTopic and FhirDiscoveryTopic
* Stop Kafka Broker
* Manually delete C:\tmp\kafka-logs and C:\tmp\zookeeper
* Restart Kafka Broker

### Enable Fhir Stream
* Set frt.stream.enable=true in tiger\frt-stream\src\main\resources\config\frt_stream.properties
* Rebuild the application
* Redeploy the application

### Setup Yahoo Kafka Manager 1.3.3.22
    https://github.com/yahoo/kafka-manager
    Refer to README.txt for detail

