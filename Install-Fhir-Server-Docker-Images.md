# Install Fhir Server Apps From Docker Images

Manually install-deploy-launch fhir applications require install tomcat and splice machine (standalone):
## Install Tomcat
1. Install Java 11
2. Start tomcat
3. Deploy Fhir Server WebApps: frt-fhir-rest.war, frt-fhir-api.war, frt-fhir-doc.war
## Install Splice Machine (standalone)
1. Install Java 8
2. Install Splice Machine (standalone)
3. Start Splice Machine
4. Create Fhir Schema
## Now Fhir Server is ready to process FHIR resource requests

To simplify installation & deploy & launch of fhir services, docker images are built and pushed to Docker Hub:
Docker Hub Account:
U: fastrivertech
P: F@stR1ver@USA

FHIR SERVER with webapps deployed : fastrivertech/tomcat-fhir-server-8088:1.0
SPLICE MACHINE with fhir schema : fastrivertech/splice-with-fhir-auto-start:1.0

# Install Docker and Docker Compose on EC2
refere to : https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html

# Run FHIR Services on EC2 Docker Way



