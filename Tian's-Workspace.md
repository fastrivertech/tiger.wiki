

## Summary of Splice Machine self-paced training
### Software requirement
   | Software | Version | Get |
   | --- | --- | --- |
   | Win10 64bit | patch 1903 | --- |
   | Docker Desktop | Community 18.09.2 | https://hub.docker.com/?overlay=onboarding |
   | SpliceMachine | docker image /standalone:1.1.23 | via Docker Desktop |

### What is splice machine
   * Splice Machine is a distributed database with in memory analyze engine Spark and HDFS data storage. 
   * Splice Machine is designed to handle large scale data storage and high concurrent data analyze.

### Properties of splice machine
Large scale, high concurrent.

### Set up of splice machine
   1. Make sure Hyper-V and Hypervisor Platform are enabled in setting -> "Turn Windows Feature on or off", if not, enable them all, click ok, wait for installing, then restart computer.
   2. Get docker desktop from https://hub.docker.com/?overlay=onboarding
   3. Install with downloaded installer, everything can go with default settings, for now.
   4. Run docker desktop from exe file, it will need several minutes to start. When it is done, check the 
right corner of task bar, it should be a small whale icon. Hover on it you should see "Docker Desktop is running".
   5. Right click the icon -> Settings -> Advanced, make sure CPUs is at least 2 and Memory is at least 4096MB. 16384MB memory is better. Click apply and wait docker ready, hover on the icon for status.
   11. To delete previously installed image, since each existing container of such images tags the image and image cannot be completely removed unless all tags have been removed, all container of such image must be doomed first, checking by `docker ps -a` and rm container by `docker rm <container>` accordingly, then we can use `docker rmi <imageID>` to delete local image.
   6. Open cmd and run: `docker run -ti --sysctl net.ipv6.conf.all.disable_ipv6=1 --name spliceserver --hostname localhost -p 1527:1527 -p 4040:4040 -p 7078:7078 -p 8080:8080 -p 8090:8090 -p 8091:8091 -p 4041:4041 -p 8081:8081 -p 8082:8082 splicemachine/standalone:1.1.23`.
   7. Port usage:

| Port | Usage | Optional |
| --- | --- | --- |
| 1527 | Database connection | No |
| 4040 | SparkUI | Yes |
| 4041 | SparkUI(Backup) | Yes |
| 7078 | Spark Cluster | No |
| 8080 | Webserver | Yes |
| 8081 | Spark Worker | No |
| 8082 | Spark Worker | No |
| 8090 | Zeppelin | Yes |
| 8091 | Spark Master | No |

   * External folder can be mounted into docker container by add `--mount type=bind,source=<source-dir>,target=<target-dir>` after `run`.

   7. After download is done, you should automatically log into the container in the /opt directory. If not, you can attach it with cmd command: `docker attach spliceserver`.
   8. in the shell of the container, run `/opt/start-all.sh`, wait for warning show up:
   ``` 
   WARNING: The (sub)resource method createNote in org.apache.zeppelin.rest.NotebookRestApi contains 
   empty path annotation.

   WARNING: The (sub)resource method getNoteList in org.apache.zeppelin.rest.NotebookRestApi contains 
   empty path annotation
   ```
   9. For training, open `localhost:8090` in web-browser to enter training.
   10. To use without notebook, simply add exit to start-all.sh, before the line start zepplin.
   
### Use of splice machine
#### Import data
   * Splice shell : `/opt/sqlshell/sqlshell.sh`
   * Function: [IMPORT_DATA](https://doc.splicemachine.com/sqlref_sysprocs_importdata.html)   
   ``` sql
   call SYSCS_UTIL.IMPORT_DATA (
	schemaName,
	tableName,
	insertColumnList | null,
	fileOrDirectoryName,
	columnDelimiter | null,
	characterDelimiter | null,
	timestampFormat | null,
	dateFormat | null,
	timeFormat | null,
	badRecordsAllowed,
	badRecordDirectory | null,
	oneLineRecords | null,
	charset | null 
   );
   ```
   * Example: `call SYSCS_UTIL.IMPORT_DATA('DEV1','import_example',null,'s3a://splice-examples/import/example1.csv',null,null,null,null,null,0,null,null,null);`
   * Other Functions: [BULK_IMPORT_HFILE](https://doc.splicemachine.com/bestpractices_ingest_bulkimport.html), [MERGE_DATA_FROM_FILE](https://doc.splicemachine.com/sqlref_sysprocs_mergedata.html); 
   * Document: https://doc.splicemachine.com/bestpractices_ingest_import.html

#### Connect with JDBC
##### Document
   * https://doc.splicemachine.com/tutorials_connectjdbc_intro.html
##### Spark
   ``` spark
   val localJDBCURL = """jdbc:splice://localhost:1527/splicedb;user=splice;password=admin"""
import java.sql.{DriverManager,Connection}
var conn = DriverManager.getConnection(localJDBCURL)
conn.setAutoCommit(false)
var statement = conn.createStatement()

def checkBalance(suppKey: Integer) : Unit = {
    var resSet = statement.executeQuery("SELECT S_ACCTBAL FROM DEV2.SUPPLIER WHERE S_SUPPKEY = " + suppKey.toString())
    while ( resSet.next() ) {
        var bl = resSet.getString("S_ACCTBAL")
        println("================ Current account balance: " + bl + " ====================");
    }
}

   ```
##### Python
   * In console
   ```
   pip install jaydebeapi
   ```
   * In python
   ``` python
   import jaydebeapi
>>> conn = jaydebeapi.connect("com.splicemachine.db.jdbc.ClientDriver",
"jdbc:splice://asdsaccount-qatest4.splicemachine-qa.io:1527/splicedb",
{'user': "yourUserId", 'password': "yourPassword", 'ssl': "basic"},
"/Users/admin/Downloads/db-client-2.6.1.1736.jar")
>>> curs = conn.cursor()
>>> curs.execute('select count(1) from sys.systables')
>>> n = curs.fetchall()
>>> n
[(<jpype._jclass.java.lang.Long object at 0x11fd61ad0>,)]
>>> int(n[0][0].value)
   ```
##### Java
   ``` java
package com.splicemachine.cs.tools

import java.sql.*;

/**
* Simple example that establishes a connection with splice and does a few basic JDBC operations
*/
public class SampleJDBC {
public static void main(String[] arg) {
    //JDBC Connection String - sample connects to local database
    String dbUrl = "jdbc:splice://localhost:1527/splicedb;user=YourUserId;password=YourPassword";
    try{
        //For the JDBC Driver - Use the Apache Derby Client Driver
        Class.forName("com.splicemachine.db.jdbc.ClientDriver");
    }catch(ClassNotFoundException cne){
        cne.printStackTrace();
        return; //exit early if we can't find the driver
    }

    try(Connection conn = DriverManager.getConnection(dbUrl)){
        //Create a statement
        try(Statement statement = conn.createStatement()){

            //Create a table
            statement.execute("CREATE TABLE MYTESTTABLE(a int, b varchar(30))");

            //Insert data into the table
            statement.execute("insert into MYTESTTABLE values (1,'a')");
            statement.execute("insert into MYTESTTABLE values (2,'b')");
            statement.execute("insert into MYTESTTABLE values (3,'c')");
            statement.execute("insert into MYTESTTABLE values (4,'c')");
            statement.execute("insert into MYTESTTABLE values (5,'c')");

            int counter=0;
            //Execute a Query
            try(ResultSet rs=statement.executeQuery("select a, b from MYTESTTABLE")){
                while(rs.next()){
                    counter++;
                    int val_a=rs.getInt(1);
                    String val_b=rs.getString(2);
                    System.out.println("record=["+counter+"] a=["+val_a+"] b=["+val_b+"]");
                }
            }
        }

    }catch (SQLException se) {
        se.printStackTrace();
    }
}
   ```
#### Database console
   * Access db console(spark) with localhost:4040
   * The console is not accessible until first spark query is ran on cluster

#### Advanced features
##### Hint
   * Document: https://doc.splicemachine.com/developers_tuning_queryoptimization.html
   * Provide hints to Splice Machine query optimizer, optimizing query manually 
   * Except joinOrder is used after From clause, use all other hints after table identifier.
   * Hint must be end of line(eg. followed with \n)

   | Hint Type	| Example | Used to Specify |
| --- | --- | --- |
| Index	| --splice-properties index=my_index | Which index to use or not use |
| Join Order | --splice-properties joinOrder=fixed | Which join order to use for two tables |
| Join Strategy | --splice-properties joinStrategy=sortmerge | How a join is processed (in conjunction with the Join Order hint) |
| Spark	| --splice-properties useSpark=true | That you want a query to run (or not run) on Spark |
| Delete | --splice-properties bulkDeleteDirectory='/path' | That you are deleting a large amount of data and want to bypass the normal write pipeline to speed up the deletion. |

***


## Procedures for Setting up FRT Stream Demo Components: Confluent, MySQL and Grafana on Wind 10
<details>
<p>

### Install Ubuntu on Win 10

1. Download Ubuntu for Win 10
   * Get app from Microsoft Store
   * Make sure the Windows Subsystem for Linux, Hyper-V and Hypervisor Platform are enabled in setting -> "Turn Windows Feature on or off", if not, enable them all, click ok, wait for installing, then restart computer.
   * Ubuntu system terminal is ready through Ubuntu app
2. Use Ubuntu visit Win 10 file system
   * file path is '/mnt/{disk_partition_name}/{path_to_file_on_windows}'
   * Eg. "C:\Users\qinti\downloads\a.cpp" => "/mnt/c/users/qinti/downloads/a.cpp"

### Confluent in Ubuntu on Win10

1. Install Java jdk 11:
   * jdk 11 can be installed via manual download(oracle jdk) or command line installation(open jdk)
   > Oracle jdk 11:
   * Download Oracle jdk 11 from https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html via Windows.
   * Copy file to Ubuntu from desired location in Ubuntu: `cp /mnt/c/users/{Username}/downloads/jdk-11.0.3_linux-x64_bin.tar.gz .`
   * Unzip: `tar -xvf jdk-11.0.3_linux-x64_bin.tar.gz`
   * Delete tar file: `rm jdk-11.0.3_linux-x64_bin.tar.gz`
   * Install: set JAVA_HOME and CLASSPATH when needed.
   > openjdk 11: 
   ~~~~ diff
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
4) 
   <del> For some reason, Kafka start is super slow, just wait. (After change to my high-end PC everything is fine now) </del>
   * Confluent console: http://localhost:8000
   * Connector port (default is 8090) can be changed at {path}/conf/server.xml
   * Since confluence contains tomcat server, if want to use with another tomcat server, additional port setting is needed.
5. Start: `PATH_TO_CONFLUENCE\bin\confluence start`
   Stop: `PATH_TO_CONFLUENCE\bin\confluence stop`

### Install MySQL on Win10

1. Get mysql installer from https://dev.mysql.com/downloads/mysql/
2. Install it following the installer, remember to check the requirement in install process
3. In mysql workbench->Administration(left panel)->MANAGEMENT->Users and Privileges->add account(bottom at main panel): Add user with username: "frt2" and password: "F@stR1ver@USA" with role: DBAdmin
4. At mysql workbench->File->open new query tab: add new schema with name "FHIR_DB" with following code and execute it, this script include schema name, table name, table matadata, and a reusable procedure that insert 1000 random records:
~~~~ sql
CREATE SCHEMA `FHIR_DB` ;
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
5) * Default port is 3306


### Install Grafana on Win10

1. Get installer from https://grafana.com/grafana/download?platform=windows
2. Install it with installer(all can follow default setting)
3. Set things accordingly
4. Run grafana as service using NSSM.exe, which is in the installation directory 
5. Stop grafana service by "Ctrl+Shift+Esc"->service->grafana(right click)->stop
   * Default port is 3000
   * If cannot see data points after zoom in, change the min interval

</p>
</details>

***

## Procedures for Setting up FRT Datalake Demo Components: Cloudera, Apache Kafka on Win 10
<details>
<p>

### Cloudera
1. Get and run virtual box installer: https://www.virtualbox.org/wiki/Downloads
   File name: VirtualBox-6.0.8-130520-Win.exe 
   * Make sure Hyper-v and Hypervisor platform are enabled in in setting -> "Turn Windows Feature on or off"
 
2. Get CDH Virtualbox verson: https://www.cloudera.com/downloads/quickstart_vms/5-13.html
   * File name: cloudera-quickstart-vm-5.13.0-0-virtualbox.zip
3. Unzip and import the unzipped file to virtualbox via virtualbox->import->choose appliance->cloudera-quickstart-vm-5.13.0-0-virtualbox-disk1.vmdk
         
   * If freeze start startup screen, try to change chipset to ICH9 in Settings->system->motherboard->chipset
   * VM should start with a CentOS loading screen, after centOS loading screen finish, might need to press ESC to step.
   * Repeat close and load vm might cause blue screen when memory is not sufficient. 
   
4. Run Cloudera Express on desktop

   * Will be super slow, just do something while waiting.

5. Start Cloudera from localhost:7180 via internet browser with username/password: cloudera/cloudera
   * start cloudera server form main page: action->start
6. Disable unneeded service: Hue/Impala/Key-Value Store/Oozie/Solr/Sqoop1/Sqoop2
   * {service_name}->action->stop
7. Install and strat kafka(do not download all updates):
``` bash
sudo yum clean all
sudo yum update
sudo yum install kafka
yum install kafka-server
sudo service kafka-server start
```
8. Configure
``` bash
vim /etc/kafka/conf/server.properties
```
   * set listeners=PLAINTEXT:192.168.56.103:9092

9. Restart server:
`sudo service kafka-server restart`

10. Power off vm and set network adapter 1 to NAT and adapter 2 to host only NAT

11. In vm manager, set shared folder, enable auto mount and in vm: 
```
mkdir /home/cloudera/shared
sudo mount -t vboxsf /home/cloudera/shared shared
```

</p></details>

***
