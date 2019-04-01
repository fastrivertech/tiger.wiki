# Confluent Platform (KAFKA/KSQL)
# Install Confluent Platform (linux)
  * Download Confluent Platform (community version): https://www.confluent.io/download/
  * Choose "Self Managed Software" (e.g. community version : 5.2.0), click Download
  * Choose download format, e.g. tar.gz, provide email, click Download - download start
  * Save the tar ball to e.g. /home/ec2-user/software/confluent-5.1.2-2.11.tar.gz
  * Unzip and untar into e.g. /home/ec2-user/confluent-5.1.2
  * Go to /home/ec2-user/confluent-5.1.2/bin, chmod +x * - make all shell scripts executable
  * Go to /home/ec2-user/confluent-5.1.2/etc, here are all configuration properties files for all the services
  * No need to customize the properties files for now, full confluent platform (including various services) should start out of the box
# Start Confluent Platform
  * Go to /home/ec2-user/confluent-5.1.2/bin, and run ./confluent start
  
# Create Data Flows
# Grafana Monitor Data Flows (Analytics)
## Create Patient Stream Analytics Dashboard

More contents comming.
