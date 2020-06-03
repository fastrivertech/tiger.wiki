### Check out and Build
1. Check out the project<br>
   svn co https://github.com/fastrivertech/tiger/trunk tiger<br>
2. Follow tiger/env.bat to set up the build environment<br>
3. Execute env.bat<br>
4. Execute mvn clean install -Dmaven.test.skip=true (false for enabling JUnit tests)<br>
5. The built artifacts locate in:<br>
* FHIR application as webapp (the deployable .war) - tiger\frt-fhir\fhir-rest\target\frt-fhir-rest.war<br>
6. Install Eclipse IDE for Java Developers Oxygen.3a Release (4.7.3a) to open any project 

### Run Junit Tests
1. go to project base directory e.g. C:\FHIR_TIGER\tiger </b>
2. Execute env.bat</b>
3. Build all modules first: Execute mvn clean install -Dmaven.test.skip=true (false for enabling JUnit tests)<br>
4. Run all junit tests: mvn test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true</b>
5. Run specific junit tests: mvn test -Dfrt.persist.store.derby=true -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest=com.frt.fhir.model.base.PatientResourceMapperTest,com.frt.fhir.model.base.PatientAndComponentMapperTest

### Setup and Start Apache Tomcat 
1. Setup Apache Tomcat 9.0.12
   1.1 Download and unzip Apache tomcat 9.0.12 from https://tomcat.appache.org<br>
   2.2 Set the environment variables<br>
&emsp;&ensp;set JAVA_HOME=C:\Java\jdk-10.0.2<br>
&emsp;&ensp;set JRE_HOME=C:\Java\jre-10.0.2<br>
&emsp;&ensp;set CATALINA_HOME=C:\apache-tomcat-9.0.12<br>
&emsp;&ensp;set CATALINA_BASE=C:\apache-tomcat-9.0.12\base<br>
   2.3 Edit C:\apache-tomcat-9.0.12\conf\tomcat-users.xml<br>
&emsp;&ensp;&lt;role rolename="admin-gui"/&gt;<br>
&emsp;&ensp;&lt;role rolename="admin-script"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-gui"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-status"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-script"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-jmx"/&gt;<br>
&emsp;&ensp;&lt;user username="admin" password="admin" roles="admin-gui,admin-script,manager-gui,manager-status,manager-script,manager-jmx"/&gt;<br>
2. Start Apache tomcat<br>
   Execute C:\apache-tomcat-9.0.12\bin\catalina start<br>
3. Start Apache tomcat in debug mode<br>
   Execute C:\apache-tomcat-9.0.12\bin\catalina jpda start<br>
   debug port (default) : 8000<br>
4. Start Apache tomcat Admin Console<br>
   http://localhost:8080 with user/passwrd - admin/admin
   
   APP URL:<br>
   http://localhost:8080/frt-fhir-doc/apidocs<br>
   http://localhost:8080/frt-fhir-rest/1.0/Patient<br>

### Deploy FHIR application as webapp
1. Drop frt-fhir-rest.war to C:\apache-tomcat-9.0.12\webapps

### Smoke Test
## Manual:

1. Install a free HTTP client<br>
2. Create a patient resource<br>
   Content-Type: application/json<br>
   Accept: application/json<br>
   POST http://localhost:8080/frt-fhir-rest/1.0/Patient<br>
   Body: tiger\frt-fhir\fhir-rest\src\test\data\general-patient-example.json<br>
3. Retrieve the newly created patient resource<br>
   GET http://localhost:8080/frt-fhir-rest/1.0/Patient/10000<br>

## Auto End to End Test:

1. Go to FRT TIGER check out root: e.g. C:\FHIR_TIGER\tiger
2. run env.bat
3. make sure tomcat and derby are both shutdown (because end to end test will use default service port 8080 for tomcat and 1527 for derby)
4. run: mvn test -DfailIfNoTests=false -Dmaven.test.failure.ignore=true -Dtest=com.frt.fhir.rest.end2end.FHIRResourceClientTest
5. Wait test to finish - takes minutes due to instrumented test delays for db server and tomcat server ready.

### Database Connection Configuration
The splice-machine default connection configuration is defined in
tiger\frt-service\src\main\resources\config\application.properties.
You need to rebuild and redeploy the application if you change the configuration.

### Apache Derby Database Configuration
<b>Embedded Mode
1. Specify -Dfrt.persist.store.derby=true<br>
2. Enable the settings in JPA persistence unit descriptor persistence.xml
   <property name="javax.persistence.jdbc.driver" value="org.apache.derby.jdbc.EmbeddedDriver">
   <property name="javax.persistence.jdbc.url" value="jdbc:derby:D:\APACHE\db-derby-10.14.2.0-bin\bin\TIGER_DB">
3. Start Apache tomcat with -Dfrt.persist.store.derby=true<br>
   set CATALINA_OPTS="-Dfrt.persist.store.derby=true"<br>
   This will set java system property frt.persist.store.derby=true, FRT mapper logic will check this property to process Clob attributes (splice machine JDBC insert Clob issue)<br>

<b>Network Mode
1. Enable the settings in JPA persistence unit descriptor persistence.xml<br>
   <property name="javax.persistence.jdbc.driver" value="org.apache.derby.jdbc.ClientDriver"/>
   <property name="javax.persistence.jdbc.url" value="jdbc:derby://localhost:1527/tiger_db"/>	
   <property name="javax.persistence.jdbc.user" value="APP"/>
   <property name="javax.persistence.jdbc.password" value="null"/>
2. Start apache derby server
    
Read README.txt in tiger/frt-schema/derby for detail





