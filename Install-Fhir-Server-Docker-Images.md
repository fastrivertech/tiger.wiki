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

open one terminal:<br>
shell-ec2-user> sudo docker run -i --network host fastrivertech/splice-with-fhir-auto-start:1.0<br>
open another terminal:<br>
shell-ec2-user> sudo docker run -i --network host fastrivertech/tomcat-fhir-server-8088:1.0<br>

wait until both servers fully started.

from any remote host, put below URL to access tomcat page:
http://<ec2 host full name>:8088

from any http client - e.g. postname, put below URL to create a patient:
POST http://<ec2 host full name>:8088/frt-fhir-rest/1.0/Patient?Content-Type=application/json&Accept=application/json
with body:
...
example:
POST http://ec2-34-219-222-188.us-west-2.compute.amazonaws.com:8088/frt-fhir-rest/1.0/Patient?Content-Type=application/json&Accept=application/json
with body:
`{
  "resourceType": "Patient",
  "id": "DEBUG-ISSUE-5-family-X-or-Y",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2013-05-28T22:12:21Z"
  },
  "language": "ru",
  "contained": [
	  {
	  "resourceType": "Organization",
	  "id": "med-org-001",
	  "text": {`

# Run FHIR Services on EC2 Docker Compose Way




