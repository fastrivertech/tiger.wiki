# Install and Setup Grafana and MySQL 
  as detailed in: https://github.com/fastrivertech/tiger/wiki/FHIR-Confluent-and-Grafana-Setup
# Create MySQL Metrics Table and Populate Time Series Using Below Script:
> USE FHIR_DB;<br>
> DROP PROCEDURE IF EXISTS DO_INSERTS;<br>
> DELIMITER //<br>
> CREATE PROCEDURE DO_INSERTS()<br>
> BEGIN<br>
> DECLARE genderStr VARCHAR(8);<br>
> DECLARE seed FLOAT;<br>
> DECLARE cnt INT;<br>
> DECLARE i INT DEFAULT 0;<br>
> WHILE (i <= 10000) DO<br>
>     SET seed = RAND();<br>
>     SET cnt = ROUND(RAND()*100);<br>
>     IF seed > 0.5 THEN SET genderStr = 'MALE';<br>
>     ELSE SET genderStr = 'FEMALE';<br>
>     END IF;<br>
>     INSERT INTO FHIR_METRICS_001 (TS, GENDER, COUNT) VALUES (NOW(), genderStr, cnt);<br>
>     SET i = i+1;<br>
>     DO SLEEP(20);<br>
> END WHILE;<br>
> END;<br>
> //<br>
> CREATE TABLE IF NOT EXISTS FHIR_METRICS_001 
  (ID BIGINT NOT NULL AUTO_INCREMENT,<br> 
   TS TIMESTAMP, <br>
   GENDER VARCHAR(8), <br>
   COUNT BIGINT, PRIMARY KEY (ID));<br>
> CALL DO_INSERTS();<br>
  * Run the script shell>mysql -u frt2 -p'F@stR1ver@USA' < ~/sql_scripts/feed_metrics.sql
  * Can put it in background (end command line with &)
# Create Grafana Dashboard
  * Open Grafana in browser: http://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:3000
  * Add Data Source (MySQL DS is among the supported DS), select "MySQL"
  * From Grafana Home page, Go to "Manage Dashboard", select Add New Dashboard, a design canvas show up with 3 buttons:<br>
    * Add Query <br>
    * Choose Visualization <br>
    * Convert To Row <br>
  * Click Add Query, a query builder panel shows up, in the Data Source pull down list, select the mySQL DS created
  * Grafana automatically retrospects the table with timestamp, and numeric columns, other columns will be candidates as "metrics", in our table FHIR_METRICS_001 we have: ID AUTO INT, TS timestamp, GENDER varchar, COUNT bigint, Grafana query builder will retrospect FHIR_DB and populate query editor GUI with appropriate columns, select (confirm) TS as timestamp, GENDER as metrics, and COUNT as value, give graph panel a title: "FHIR-PATIENT-INFLUX-GENDER-COUNT", move to visualization configuration section, choose graph style: bar graph e.g. and leave everything else default, save the query and visualization settings, wait a while, dynamic graph will be showing.<br>
  * At dashboard showing page, at upper right corner among tool bar icons, there is a time picker pull down menu, the default is showing range : last 6 hours, you cab pull down and choose last 15 mins, to see more recent statistics.<br>
