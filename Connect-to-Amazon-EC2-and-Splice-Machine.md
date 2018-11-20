### Connect to Amazon EC2 VM
1. Refer to https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html
2. Launch PuTTy
3. Load tiger.ppk
   PuTTY: Connection/SSH/Auth/load/(Display, Attempt authentication, Attempt TIS SSH+1)
4. use SSH to connect to ec2-user@ec2-54-202-187-87.us-west-2.compute.amazonaws.com

### Amazon EC2 VM Connection Public/Private Key
Before you use the key, you need to update its permissions. Otherwise, you will get 
"Permissions for 'tiger-nc.pem' are too open.
 It is required that your private key files are NOT accessible by others.
 This private key will be ignored.
 Load key "tiger-nc.pem": bad permissions"
* Download the key from Amazon EC2
* Windows 10, go to File -> Properties -> Security (tab) and remove all users and groups except for your active user


### Connect to EC2 Instance Using WinSCP
1. Install WinSCP on your machine (https://winscp.net/eng/download.php)
2. Launch WinSCP, provide login info to EC2 host:
* Host Name: ec2-54-202-187-87.us-west-2.compute.amazonaws.com (this might change if instance restarted)
* User: ec2-user 
* Password: (left blank)
* Protocol: SFTP
* Port: 22

![Fill in login info](images/winscp_configure_login.jpg)

Click "Advanced..." to further provide secure login private key (e.g. located at D:\FHIR_TIGER\EC2\tiger.ppk on the local machine), as shown below:
![IMAGES](images/winscp_ssh_auth_set_privatekey.jpg)
3. Select the newly created site and click login, after displaying connecting and authenticating progress, you'll see an explorer like view of local and remote host hierarchies:
![Explorer like view of local host and EC2 host](images/winscp_ec2_view.jpg)
### Connect to Splice Machine
1. Launch SP client console
2. CD /home/ec2-user/standalone/bin
3. Execute ./sqlshell.sh
4. Connect to the schema: splice>connect 'jdbc:splice://localhost:1527/splicedb;user=YourUserId;password=YourPassword';
5. Drop patient tables: splice>run '/home/ec2-user/frt/drop_patient_tables.sql';
6. Create patient tables: splice>run '/home/ec2-user/frt/create_patient_tables.sql';
7. Select patient resources: splice>select p.patient_id, p.active, p.gender, n.humanname_id, n.use, n.family from Patient p inner join patient_humanname n on p.patient_id = n.patient_id;
8. Delete the patient resources:
   delete from patient where patient_id = 10000;
   delete from patient_humanname where patient_id = 10000;
### Connect to Splice Machine Using JDBC Client (e.g. SQUIRREL)
1. Install Squirrel JDBC Client (http://squirrel-sql.sourceforge.net)
2. Launch Squirrel JDBC Client
3. Add Splice Machine JDBC Client Driver (class name: com.splicemachine.db.jdbc.Client):
![Add SP DB driver](images/add_sp_db_driver.jpg)
4. Create Splice Machine DB Session (Alias: SP_EC2_DB) Using JDBC Driver created in step 3:
![Create Session To Splice Machine DB](images/create_alias_from_SP_DB_driver.jpg)
5. Connect ..., Select SP_EC2_DB, Refresh, All Schemas will show up, SQLJ, SYS, SYSCAT, ... YOURUSERID,...
6. Expand node YOURUSERID, Expand sub-node TABLE, There you can browse, query and manipulate seeded FHIR tables.
![Splice Machine DB View](images/jdbc_client_SP_DB.jpg)
7. Select Schema YOURUSERID, on the right panel, use "Object" TAB to browse Tables, Views, Procedures, use "SQL" TAB to write SQL statements and execute it...




