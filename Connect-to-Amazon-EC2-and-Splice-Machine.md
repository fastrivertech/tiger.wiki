### Connect to Amazon EC2 VM
1. Refer to https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html
2. Launch PuTTy
3. Load tiger.ppk
   PuTTY: Connection/SSH/Auth/load/(Display, Attempt authentication, Attempt TIS SSH+1)
4. use SSH to connect to ec2-user@ec2-54-202-187-87.us-west-2.compute.amazonaws.com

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



