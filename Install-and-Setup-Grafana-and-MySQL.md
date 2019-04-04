# Install and Setup Grafana and MySQL as detailed in: https://github.com/fastrivertech/tiger/wiki/FHIR-Confluent-and-Grafana-Setup
# Create MySQL Metrics Table and Populate Time Series Using Below Script:
> USE FHIR_DB;
> DROP PROCEDURE IF EXISTS DO_INSERTS;
> DELIMITER //
> CREATE PROCEDURE DO_INSERTS()
> BEGIN
> DECLARE genderStr VARCHAR(8);
> DECLARE seed FLOAT;
> DECLARE cnt INT;
> DECLARE i INT DEFAULT 0;
> WHILE (i <= 10000) DO
>     SET seed = RAND();
>     SET cnt = ROUND(RAND()*100);
>     IF seed > 0.5 THEN SET genderStr = 'MALE';
>     ELSE SET genderStr = 'FEMALE';
>     END IF;
>     INSERT INTO FHIR_METRICS_001 (TS, GENDER, COUNT) VALUES (NOW(), genderStr, cnt);
>     SET i = i+1;
>     DO SLEEP(20);
> END WHILE;
> END;
> //
> CREATE TABLE IF NOT EXISTS FHIR_METRICS_001 (ID BIGINT NOT NULL AUTO_INCREMENT, TS TIMESTAMP, GENDER VARCHAR(8), COUNT BIGINT, PRIMARY KEY (ID));
> CALL DO_INSERTS();
  * Run the script shell>mysql -u frt2 -p'F@stR1ver@USA' < ~/sql_scripts/feed_metrics.sql
  * Can put it in background (end command line with &)
# Create Grafana Dashboard
  * Open Grafana in browser: http://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:3000
  * Add Data Source (MySQL DS is among the supported DS), select "MySQL"
  * From Grafana Home page, Go to "Manage Dashboard", select Add New Dashboard, a design canvas show up with 3 buttons:
    * Add Query
    * Choose Visualization
    * Convert To Row
  * Click Add Query, a query builder panel shows up, in the Data Source pull down list, select the mySQL DS created
  * Grafana automatically retrospects the table with timestamp, and numeric columns, other columns will be candidates as "metrics", in our table FHIR_METRICS_001 we have: ID AUTO INT, TS timestamp, GENDER varchar, COUNT bigint, Grafana query builder will retrospect FHIR_DB and populate query editor GUI with appropriate columns, select (confirm) TS as timestamp, GENDER as metrics, and COUNT as value, give graph panel a title: "FHIR-PATIENT-INFLUX-GENDER-COUNT", move to visualization configuration section, choose graph style: bar graph e.g. and leave everything else default, save the query and visualization settings, wait a while, dynamic graph will be showing.
  * At dashboard showing page, at upper right corner among tool bar icons, there is a time picker pull down menu, the default is showing range : last 6 hours, you cab pull down and choose last 15 mins, to see more recent statistics.