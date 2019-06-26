
## Procedures for Setting up FRT Stream Demo Components: Confluent, MySQL and Grafana

<details> <summary>Confluent in Ubuntu on Win10</summary> 
<p>

1. Install Java jdk 11:
~~~~ Shell
sudo apt install default-jre
sudo apt install openjdk-11-jre-headless
~~~~
2. Install confluent 5.2.2:
* Download tar file from https://www.confluent.io/download/ to desired directory
* Unzip file and set scripts executable:
~~~~ Shell
tar -xvf confluent-5.2.2-2.12.tar.gz
chmod +x confluent-5.2.2/bin/*
~~~~
3. Start Confluent:
~~~~ bash
confluent-5.1.2/bin/confluent start
~~~~
* For some reason, Kafka start is super slow, just wait.
* Server port (default is 8000) and the connector port (default is 8090) 

</p>
</details>

<details><summary>MySQL on Win10</summary><p>

1. get mysql installer from https://dev.mysql.com/downloads/mysql/
2. install it, remember to check the requirement in install process
3. add user with username: "frt2" and password: "F@stR1ver@USA" as DBAdmin
4. at mysql workbench: add new schema with name "FHIR_DB" with following code:
~~~~ sql
DROP PROCEDURE IF EXISTS DO_INSERTS;
DELIMITER //
CREATE PROCEDURE DO_INSERTS()
BEGIN
DECLARE genderStr VARCHAR(8);
DECLARE seed FLOAT;
DECLARE cnt INT;
DECLARE i INT DEFAULT 0;
WHILE (i <= 10000) DO
SET seed = RAND();
SET cnt = ROUND(RAND()*100);
IF seed > 0.5 THEN SET genderStr = 'MALE';
ELSE SET genderStr = 'FEMALE';
END IF;
INSERT INTO FHIR_METRICS_001 (TS, GENDER, COUNT) VALUES (NOW(), genderStr, cnt);
SET i = i+1;
DO SLEEP(20);
END WHILE;
END;
//
CREATE TABLE IF NOT EXISTS FHIR_METRICS_001 (ID BIGINT NOT NULL AUTO_INCREMENT,
TS TIMESTAMP, 
GENDER VARCHAR(8), 
COUNT BIGINT, PRIMARY KEY (ID));
CALL DO_INSERTS();
~~~~
* Default port is 3306

</p>
</details>

<details><summary>Grafana on Win10</summary>
<p>

1. Get installer from https://grafana.com/grafana/download?platform=windows
2. Install it
3. Set things accordingly
* Default port is 3000
* If cannot see data points after zoom in, change the min interval

</p>
</details>

## Procedures for Setting up FRT Datalake Demo Components: Cloudera, Apache Kafka
<details><summary>Cloudera</summary>
<p>

1. Get virtual box: https://www.virtualbox.org/wiki/Downloads
* Make sure Hyper-v and Hypervisor platform are enabled in Windows features.
2. Get CDH Virtualbox verison: https://www.cloudera.com/downloads/quickstart_vms/5-13.html
3. Unzip and import the file to virtualbox.
* If freeze start startup screen, try to change chipset to ICH9
* After centOS screen finish loading, might need to press ESC to step.
* Repeat close and load vm might cause blue screen when memory is not sufficient. 
4. Run Cloudera Express on desktop
* Will be super slow, just do something while waiting.
5. Start Cloudera from localhost:7180 with cloudera/cloudera
6. Disable unneeded service: Hue/Impala/Key-Value Store/Oozie/Solr/Sqoop1/Sqoop2
7. Install and strat kafka:
``` bash
sudo yum clean all
sudo yum update
```
* Type N when prompt if download all update
``` bash
sudo yum install kafka
yum install kafka-server
sudo service kafka-server start
```
8. Configure
``` bash
vim /etc/kafka/conf/server.properties
```
set listeners=PLAINTEXT:192.168.56.103:9092

9. Restart server:
`sudo service kafka-server restart`

10. Power off vm and set network adapter 1 to NAT and adapter 2 to host only NAT

11. In vm manager, set shared folder, enable auto mount and in vm: 
```
mkdir /home/cloudera/shared
sudo mount -t vboxsf /home/cloudera/shared shared
```
</p>
</details>





