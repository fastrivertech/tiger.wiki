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

### Run FHIR application as Spring Boot
1. cd tiger and run .\run_springboot.bat
2. the Spring Boot FHIR application will start with embedded tomcat ready to process request at port: 8080
`  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.1.0.RELEASE)

2018-11-26 14:06:59.909  INFO 504 --- [           main] c.f.f.springboot.rest.FHIRApplication    : Starting FHIRApplicat
ion v1.0.0-SNAPSHOT on EAGLE-PC with PID 504 (D:\FHIR_TIGER\tiger\frt-fhir\fhir-springboot\target\frt-fhir-springboot.ja
...........
2018-11-26 14:07:04.841  INFO 504 --- [           main] o.s.web.context.ContextLoader            : Root WebApplicationCo
ntext: initialization completed in 4808 ms
2018-11-26 14:07:04.904  INFO 504 --- [           main] o.s.b.w.servlet.ServletRegistrationBean  : Servlet dispatcherSer
vlet mapped to [/]
2018-11-26 14:07:04.919  INFO 504 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'char
acterEncodingFilter' to: [/*]
2018-11-26 14:07:04.919  INFO 504 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'hidd
enHttpMethodFilter' to: [/*]
2018-11-26 14:07:04.919  INFO 504 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'form
ContentFilter' to: [/*]
2018-11-26 14:07:04.919  INFO 504 --- [           main] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'requ
estContextFilter' to: [/*]
2018-11-26 14:07:05.122  INFO 504 --- [           main] ca.uhn.fhir.util.VersionUtil             : HAPI FHIR version is:
 3.4.0
2018-11-26 14:07:05.122  INFO 504 --- [           main] ca.uhn.fhir.context.FhirContext          : Creating new FHIR con
text for FHIR version [DSTU3]
2018-11-26 14:07:05.559  INFO 504 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing Executor
Service 'applicationTaskExecutor'
2018-11-26 14:07:06.199  INFO 504 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on por
t(s): 8080 (http) with context path ''
2018-11-26 14:07:06.199  INFO 504 --- [           main] c.f.f.springboot.rest.FHIRApplication    : Started FHIRApplicati
on in 7.351 seconds (JVM running for 8.208)
`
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
