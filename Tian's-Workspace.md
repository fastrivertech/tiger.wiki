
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

</p>
</details>

## Procedures for Setting up FRT Datalake Demo Components: Cloudera, Apache Kafka






