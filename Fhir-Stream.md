
### Setup Apache Kafka 
* Download Apache Kafka 2.12-2.1.0 from https://kafka.apache.org/downloads
* Install (unzip) to C:\apache\kafka\kafka_2.12-2.1.0
* Setup the environment variables: Run tiger\env.bat

### Setup Fhir Product
* unzip frt-service-package-1.0.0-SNAPSHOT to a work folder, e.g., [FRT_HOME] = C:\work

### Start and Stop Kafka Broker
* [FRT_HOME]\stream\scripts\start.bat
* [FRT_HOME]\stream\scripts\stop.bat

### Create FhirTopic and FhirDiscoveryTopic
* [FRT_HOME]\stream\scripts\create-topic.bat
* [FRT_HOME]\stream\scripts\create-discovery-topic.bat

### Feed Fhir Messages to FhirTopic
* Put messages (patient.json) in [FRT_HOME]\data
* [FRT_HOME]\bin\fhir-stream-writer.bat ..\data

### Start Fhir Discovery
* [FRT_HOME]\bin\realtime.bat
* [FRT_HOME]\stream\read-metrics.bat FhirDiscoveryTopic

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

