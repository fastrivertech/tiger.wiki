# Confluent Platform (KAFKA/KSQL)
# Install Confluent Platform (Linux)
  * Download Confluent Platform (community version): https://www.confluent.io/download/
  * Choose "Self Managed Software" (e.g. community version : 5.2.0), click Download
  * Choose download format, e.g. tar.gz, provide email, click Download - download start
  * Save the tar ball to e.g. /home/ec2-user/software/confluent-5.2.0-2.12.tar.gz
  * gunzip and untar into e.g. /home/ec2-user/confluent-5.2.0
  * Go to /home/ec2-user/confluent-5.2.0/bin, chmod +x * - make all shell scripts executable
  * Go to /home/ec2-user/confluent-5.2.0/etc, here are all configuration properties files for all the services
  * No need to customize the properties files for now, full confluent platform (including various services) should start out of the box
  * Install JDK 8u201 X64 or above <br>
    sudo rpm -ivh jdk-8u201-linux-x64.rpm

# Start Confluent Platform
  * Go to /home/ec2-user/confluent-5.1.2/bin, and run ./confluent start
> [ec2-user@ip-172-31-35-66 bin]$ ./confluent start <br>
This CLI is intended for development only, not for production <br>
https://docs.confluent.io/current/cli/index.html <br>
Using CONFLUENT_CURRENT: /tmp/confluent.QNUGgvqc <br>
Starting zookeeper <br>
zookeeper is [UP] <br>
Starting kafka <br>
kafka is [UP] <br>
Starting schema-registry <br>
schema-registry is [UP] <br>
Starting kafka-rest <br>
kafka-rest is [UP] <br>
Starting connect <br>
connect is [UP] <br>
Starting ksql-server <br>
ksql-server is [UP] <br>
Starting control-center <br>
control-center is [UP] <br>
 <br>

* Go to Control Center 
  * Open URL in a browser (e.g. on a remote machine): http://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:9021
  * Where you can check system metrics, create KAFKA topics, KSQL streams/aggregate tables, KAFKA connects
 
# Create Data Flows
* From KAFKA CLI
  * cd /home/ec2-user/confluent-5.1.2/bin
  * ./ksql - this will enter ksql CLI mode - CLI will connect to KSQL server at: 
  * CLI v5.1.2, Server v5.1.2 located at http://localhost:8088
  * type show topics to see all the created KAFKA topics (including internal topics)
  * Create KSQL stream from topic:<br>
> CREATE STREAM FHIR_PATIENT_STREAM \ <br>
   (resourceType VARCHAR, \ <br>
   id VARCHAR, \ <br>
   text VARCHAR, \ <br>
   identifier VARCHAR, \ <br>
   active BOOLEAN, \ <br>
   name VARCHAR, \ <br>
   telecom VARCHAR, \ <br>
   gender VARCHAR, \ <br>
   birthDate VARCHAR, \ <br>
   _birthDate VARCHAR, \ <br>
   deceaseBoolean BOOLEAN, \ <br>
   address VARCHAR, \ <br>
   photo VARCHAR, \ <br>
   maritalStatus VARCHAR, \ <br>
   contact VARCHAR, \ <br>
   animal VARCHAR, \ <br>
   communication VARCHAR, \ <br>
   managingOrganization VARCHAR, \ <br>
   link VARCHAR  ) \ <br>
  WITH (KAFKA_TOPIC='FhirTopic', \ <br>
        VALUE_FORMAT='JSON'); <br>

   * Create KSQL aggregate tables, as shown below:<br>
> CREATE TABLE PATIENT_GENDER_GRP_TABLE AS \ <br>
  SELECT gender, \ <br>
         COUNT(*) \ <br>
  FROM FHIR_PATIENT_STREAM \ <br>
  WINDOW SESSION (120 SECONDS) \ <br>
  GROUP BY gender; <br>
   * Create KSQL CSAS (Create Stream As Select) with a destination topic name:<br>
> CREATE STREAM FHIR_PATIENT_STREAM_DATA WITH (VALUE_FORMAT='JSON') AS \ <br>
SELECT  \ <br>
   resourceType, \ <br>
   id, \ <br>
   text, \ <br>
   identifier, \ <br>
   active, \ <br>
   name, \ <br>
   telecom, \ <br>
   gender, \ <br>
   birthDate, \ <br>
   _birthDate, \ <br>
   deceaseBoolean, \ <br>
   address, \ <br>
   photo, \ <br>
   maritalStatus, \ <br>
   contact, \ <br>
   animal, \ <br>
   communication, \ <br>
   managingOrganization, \ <br>
   link \ <br>
FROM FHIR_PATIENT_STREAM <br>
   * Show Topics:<br>
> ksql> show topics;<br>
 Kafka Topic              | Registered | Partitions | Partition Replicas | Consumers | ConsumerGroups <br>
---------------------------------------------------------------------------------------------------<br>
FHIR_PATIENT_STREAM_DATA  | true       | 4          | 1                  | 0         | 0           <br>
FhirTopic2                | true       | 1          | 1                  | 3         | 3           <br>
PATIENT_GENDER_GRP_TABLE  | true       | 4          | 1                  | 0         | 0           <br>
------------------------------------------------------------------------------------------<br>
   * Show Streams:<br>
> ksql> show streams; <br>
 Stream Name              | Kafka Topic              | Format <br>
-------------------------------------------------------------- <br>
 FHIR_PATIENT_STREAM_DATA | FHIR_PATIENT_STREAM_DATA | JSON <br>
 FHIR_PATIENT_STREAM      | FhirTopic2               | JSON <br>
-------------------------------------------------------------- <br>
   * Show Tables:<br>
ksql> show tables;<br>
> Table Name               | Kafka Topic              | Format | Windowed <br>
------------------------------------------------------------------------- <br>
 PATIENT_GENDER_GRP_TABLE | PATIENT_GENDER_GRP_TABLE | JSON   | true <br>
------------------------------------------------------------------------- <br>
# From FhirTopic To File Sink
  * Create KAFKA Topic: FhirTopic
    * From Control Center Web GUI or
    * Using Confluent CLI: 
      * Go to Confluent Install Dir<br>
        * ./bin/kafka-topics --zookeeper localhost:2181 --create --topic FhirTopic --partitions 1 --replication-factor 1
      * Response looks like below:
        * Created topic "FhirTopic"
  * Customize Schema Registry Config For JSON Format:
    * cd <CONFLUENT-HOME>
    * cp ./etc/schema-registry/connect-avro-standalone.properties ./etc/schema-registry/connect-json-standalone.properties
    * Open connect-json-standalone.properties in an editor
    * Locate the following parameters and make the changes as shown below:<br>
> FROM:<br>
> key.converter=io.confluent.connect.avro.AvroConverter<br>
> key.converter.schema.registry.url=http://localhost:8081<br>
> value.converter=io.confluent.connect.avro.AvroConverter<br>
> value.converter.schema.registry.url=http://localhost:8081<br>
> TO:
> key.converter=org.apache.kafka.connect.json.JsonConverter<br>
> key.converter.schema.registry.url=http://localhost:8081<br>
> key.converter.schemas.enable=false<br>
> value.converter=org.apache.kafka.connect.json.JsonConverter<br>
> value.converter.schema.registry.url=http://localhost:8081<br>
> value.converter.schemas.enable=false<br>
  * Customize KAFKA File Sink Connect Config For JSON Format:
    * cd <CONFLUENT-HOME>
    * cp ./etc/kafka/connect-file-sink.properties ./etc/kafka/connect-file-sink-no-schemas.properties
    * Open connect-file-sink-no-schemas.properties in an editor
    * Set connect name, class, task.max, file(destination), and source topic as below:<br>
> name=fhir-patient-file-sink
> connector.class=FileStreamSink
> tasks.max=1
> file=/home/ec2-user/TOPIC_TO_FILE_SINK.txt
> topics=FhirTopic2 <br>
* Add parameter settings as shown: <br> 
> key.converter=org.apache.kafka.connect.storage.StringConverter
> key.converter.schemas.enable=false
> value.converter=org.apache.kafka.connect.json.JsonConverter
> value.converter.schemas.enable=false
* Start File Sink Connect:<br>
> ./bin/connect-standalone ./etc/schema-registry/connect-json-standalone.properties \
>       ./etc/kafka/connect-file-sink-no-schemas.properties
* Observe stdout until connect worker started successfully
  * Command can be started in back ground and stdout redirected to a trace file and tail -f the trace file
  * If connect start aborted due to "address already in use", the reason could be that confluent start already started a kafka-connect component, use confluent stop connect, then try to start connect as instructed in previous step
* Deploy FRT service pack e.g. under /home/ec2-user/frt_services
* Create a sample data directory e.g./home/ec2-user/frt_services/data, and copy sample patient json files there
* cd  /home/ec2-user/frt_services/bin
* ./fhir-stream-write.sh ../data, and observe stdout for patient json published to "FhirTopic"
* Observe /home/ec2-user/TOPIC_TO_FILE_SINK.txt - all the patient json strings are appended

# From FhirToipic To JDBC Sink

# Grafana Monitor Data Flows (Analytics)
# Download Grafana from : https://grafana.com/grafana/download
# Pick OS, e.g. linux 
* wget https://dl.grafana.com/oss/release/grafana-6.0.2-1.x86_64.rpm
* sudo yum localinstall grafana-6.0.2-1.x86_64.rpm <br>
# Start Grafana:
* sudo service grafana-server start
# Open Grafana URL in a browser (e.g. on a remote machine):
* http://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:3000
  
# Create Patient Stream Analytics Dashboard


