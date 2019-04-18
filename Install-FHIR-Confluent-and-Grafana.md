# Install Confluent Platform (Linux)
  * Download Confluent Platform (community version): https://www.confluent.io/download/
  * Choose "Self Managed Software" (e.g. community version : 5.2.0), click Download
  * Choose download format, e.g. tar.gz, provide email, click Download - download start
  * Save the tar ball to e.g. /home/ec2-user/software/confluent-5.2.0-2.12.tar.gz
  * gunzip and untar into e.g. /home/ec2-user/confluent-5.2.0
  * Go to /home/ec2-user/confluent-5.2.0/bin, chmod +x * - make all shell scripts executable
  * Go to /home/ec2-user/confluent-5.2.0/etc, here are all configuration properties files for all the services
  * No need to customize the properties files for now, full confluent platform (including various services) should start out of the box
  * Install JDK 8u201 X64 or above <br>
    sudo rpm -ivh jdk-8u201-linux-x64.rpm

# Start Confluent Platform
  * Go to /home/ec2-user/confluent-5.1.2/bin
  * Run ./confluent start

* Go to Control Center 
  * Open URL in a browser (e.g. on a remote machine): http://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:9021
  * Where you can check system metrics, create KAFKA topics, KSQL streams/aggregate tables, KAFKA connects

# Exercise Demo
  Goto tiger/frt-demo/template and follow the README.txt 
 
# Install Grafana 
  * Download and install Grafana from: https://grafana.com/grafana/download
    * sudo yum install wget 
    * wget https://dl.grafana.com/oss/release/grafana-6.0.2-1.x86_64.rpm
    * sudo yum localinstall grafana-6.0.2-1.x86_64.rpm <br>
  * Start Grafana:
    * sudo service grafana-server start
  * Open Grafana URL in a browser:
    * http://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:3000 <br>
    (default userid/password: admin/admin)
  * Install plugins (directly from GRafana Lab)
    * sudo grafana-cli plugins install grafana-piechart-panel
    * sudo grafana-cli plugins install grafana-clock-panel
    * sudo service grafana-server restart
  * Install plugins (for those not registered with GRafana Lab, e.g. from github)
    * Install GroupBarChart-panel
    * Clone github repository into your plugin directory (e.g./var/lib/grafana/plugins)
    * cd /var/lib/grafana/plugins
    * sudo git clone https://github.com/gipong/grafana-groupedbarchart-panel.git
    * sudo service grafana-server restart

# Install MySQL
  * Check out wiki page: https://github.com/fastrivertech/tiger/wiki/Install-MySQL-on-EC2-(RHEL7)
