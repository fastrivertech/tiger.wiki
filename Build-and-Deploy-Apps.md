### Check out and Build
1. Check out the project<br>
   svn co https://github.com/fastrivertech/tiger/trunk tiger<br>
2. Follow tiger/env.bat to set up the build environment<br>
3. Execute env.bat<br>
4. Execute mvn clean install -Dmaven.test.skip=true (false for enabling JUnit tests)<br>
5. The built artifacts locate in:<br>
* FHIR application as webapp (the deployable .war) - tiger\frt-fhir\fhir-rest\target\frt-fhir-rest.war<br>
* FHIR application as Spring Boot app (the main .jar) - tiger\frt-fhir\fhir-springboot\target\frt-fhir-springboot.jar<br>
6. Install Eclipse IDE for Java Developers Oxygen.3a Release (4.7.3a) to open any project 

### Setup and Start Apache Tomcat 
1. Setup Apache Tomcat 9.0.12
   1.1 Download and unzip Apache tomcat 9.0.12 from https://tomcat.appache.org<br>
   2.2 Set the environment variables<br>
&emsp;&ensp;set JAVA_HOME=C:\Java\jdk-10.0.2<br>
&emsp;&ensp;set JRE_HOME=C:\Java\jre-10.0.2<br>
&emsp;&ensp;set CATALINA_HOME=C:\apache-tomcat-9.0.12<br>
&emsp;&ensp;set CATALINE_BASE=C:\apache-tomcat-9.0.12\base<br>
   2.3 Edit C:\apache-tomcat-9.0.12\conf\tomcat-users.xml<br>
&emsp;&ensp;&lt;role rolename="admin-gui"/&gt;<br>
&emsp;&ensp;&lt;role rolename="admin-script"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-gui"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-status"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-script"/&gt;<br>
&emsp;&ensp;&lt;role rolename="manager-jmx"/&gt;<br>
&emsp;&ensp;&lt;user username="admin" password="admin" roles="admin-gui,admin-script,manager-gui,manager-status,manager-script,manager-jmx"/&gt;<br>
2. Start Apache tomcat<br>
   Execute C:\apache-tomcat-9.0.12\bin\catlina start<br>
3. Start Apache tomcat Admin Console<br>
   http://localhost:8080 with user/passwrd - admin/admin

### Deploy FHIR application as webapp
1. Drop frt-fhir-rest.war to C:\apache-tomcat-9.0.12\webapps

### Run FHIR application as Spring Boot Application
1. cd tiger and run .\run_springboot.bat
2. the Spring Boot FHIR application will start (with embedded tomcat) ready to process request at port: 8080
when seeing below message on the console:<br>
****....<br>****
****2018-11-26 14:07:06.199  INFO 504 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on por****
****t(s): 8080 (http) with context path ''<br>****
****2018-11-26 14:07:06.199  INFO 504 --- [           main] c.f.f.springboot.rest.FHIRApplication    : Started FHIRApplicati****
****on in 7.351 seconds (JVM running for 8.208)<br>****

### Debug FHIR application (Spring Boot) in Eclipse
1. Launch Eclipse Oxygen
2. Import FHIR into Eclipse - Select File->Import->Maven->Existing Maven Project, browse to root dir .\tiger
3. Wait all modules resolved and built, then select 'frt-fhir-springboot'
4. Select Run->Debug Configuration...->Add FHIRApplication (with main() method) as Java Application
5. Select module 'frt-fhir-springboot', Click debug button pull-down list and choose FHIRApplication
![Eclipse select maven module to debug](images/select_module_to_debug.jpg)
6. Eclipse switch to debug view as shown below:
![Eclipse debug view: Spring Boot Rest App started and ready to serve](images/observe_console_until_fhir_app_started.jpg)
7. Observe console output until FHIRApplication has been started
8. Now set break points and send requests from any http client

### Smoke Test
1. Install a free HTTP client<br>
2. Create a patient resource<br>
   Content-Type: application/json<br>
   Accept: application/json<br>
   POST http://localhost:8080/frt-fhir-rest/1.0/Patient<br>
   Body: tiger\frt-fhir\fhir-rest\src\test\data\general-patient-example.json<br>
3. Retrieve the newly created patient resource<br>
   GET http://localhost:8080/frt-fhir-rest/1.0/Patient/10000<br>

### Database Connection Configuration
The splice-machine default connection configuration is defined in
tiger\frt-service\src\main\resources\config\application.properties.
You need to rebuild and redeploy the application if you change the configuration.
