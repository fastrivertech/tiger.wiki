### Check out and Build
1. Check out the project<br>
   svn co https://github.com/fastrivertech/tiger/trunk tiger<br>
2. Follow tiger/env.bat to set up the build environment<br>
3. Execute env.bat<br>
4. Execute mvn clean install -Dmaven.test.skip=true (false for enabling JUnit tests)<br>
5. The built artifacts locate in tiger\frt-fhir\fhir-rest\target\frt-fhir-rest.war<br>

### Deploy 
1. Setup Apache Tomcat 9.0.12
   1.1 Download and unzip Apache tomcat 9.0.12 from https://tomcat.appache.org<br>
   2.2 Set the environment variables<br>
       set JAVA_HOME=C:\Java\jdk-10.0.2<br>
       set JRE_HOME=C:\Java\jre-10.0.2<br>
       set CATALINA_HOME=C:\apache-tomcat-9.0.12<br>
       set CATALINE_BASE=C:\apache-tomcat-9.0.12\base<br>        
   2.3 Edit C:\apache-tomcat-9.0.12\conf\tomcat-users.xml<br>
       <role rolename="admin-gui"/><br>
       <role rolename="admin-script"/><br>
       <role rolename="manager-gui"/><br>
       <role rolename="manager-status"/><br>    
       <role rolename="manager-script"/><br>
       <role rolename="manager-jmx"/><br>  
       <user username="admin" password="admin" roles="admin-gui,admin-script,manager-gui,manager-status,manager-script,manager-jmx"/><br>
2. Start Apache tomcat<br>
   Execute C:\apache-tomcat-9.0.12\bin\catlina start<br>


