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
Install Docker CE (Using docker's repository)

Set up Docker’s repositories and install from them:
Before you install Docker CE for the first time on a new host machine, 
you need to set up the Docker repository. 
Afterward, you can install and update Docker from the repository.

SET UP THE REPOSITORY
Install required packages. 
yum-utils provides the yum-config-manager utility, 
and device-mapper-persistent-data and lvm2 are required by the devicemapper storage driver.

$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2

Use the following command to set up the stable repository.

$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

INSTALL DOCKER CE

Install the latest version of Docker CE and containerd, 
or go to the next step to install a specific version:

$ sudo yum install docker-ce docker-ce-cli containerd.io

If prompted to accept the GPG key, verify that the fingerprint matches 060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35, and if so, accept it.

Start Docker.

$ sudo systemctl start docker
Verify that Docker CE is installed correctly by running the hello-world image.

$ sudo docker run hello-world

Install Docker on EL7 can follow the instructions from the link: https://docs.docker.com/install/linux/docker-ce/centos/ <br>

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

# STOP FHIR Server and Splice Machine Server
As described in previous section, FHIR Server and Splice Machine Server started by sudo docker run -i --network host <image-id> are actually docker containers respectively, to stop them, use below command: <br>
open a terminal: <br>
1. find container ID using: sudo docker ps
2. stop container using: sudo docker container stop <container-ID>

# Run FHIR Services on EC2 Docker Compose Way

1. Open a terminal
2. Create a directory with any name, e.g. /home/ec2-user/fhir-service-compose
3. Create a text file: docker-compose.yml
4. Paste below into it (note docker-compose.yml is indentation significant - below '#' represent a space, e.g '###' represent 3 spaces):
> 
version: '3' <br>
services: <br>
##fhir: <br>
####image: "fastrivertech/tomcat-fhir-server-8088:1.0" <br>
####ports: <br>
######- "8088:8088" <br>
######network_mode: host <br>
##splice: <br>
####image: "fastrivertech/splice-with-fhir-auto-start:1.0" <br>
####ports: <br>
######- "1527:1527" <br>
####network_mode: host <br>

5. Run docker compose at the directory - /home/ec2-user/fhir-service-compose like below example: <br>
   shell-ec2-user> sudo docker-compose up
6. Wait both servers fully started and wars deployed etc.
7. Now Fhir Services are ready at port 8088, requests can be sent from remote machines.

# STOP FHIR Server and Splice Machine Server Docker Compose Way
1. Go to the directory where the docker-compose.yml located
2. Run sudo docker-compose down
3. OR just CTRL-C in the terminal where sudo docker-compose up is executed - both servers print traces to stdout, after a while, should see info display indicating respective servers stopped.

THE END OF PAGE




