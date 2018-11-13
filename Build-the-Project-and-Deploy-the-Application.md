### Check out and Build
1. Check out the project
   svn co https://github.com/fastrivertech/tiger/trunk tiger
2. Follow tiger/env.bat to set up the build environment
3. Execute env.bat
4. Execute mvn clean install -Dmaven.test.skip=true (false for enabling JUnit tests)
5. The bulit artifects locate in tiger\frt-fhir\fhir-rest\target\frt-fhir-rest.war

### Deploy 
1. Setup Appache Tomcat 9.0.12
   1.1 Download and unzip appache tomcat 9.0.12 from https://tomcat.appache.org
   2.2 Set the environment variables
       set JAVA_HOME=C:\Java\jdk-10.0.2
       set JRE_HOME=C:\Java\jre-10.0.2
       set CATALINA_HOME=C:\apache-tomcat-9.0.12
       set CATALINE_BASE=C:\apache-tomcat-9.0.12\base        




