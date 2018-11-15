### Install Standalone Version Splice Machine
Refer to
https://github.com/splicemachine/spliceengine/blob/branch-2.7/platforms/std/docs/STD-installation.md

### Install Enterprise Edition Splice Machine
Refer to
https://github.com/splicemachine/spliceengine/blob/branch-2.7/platforms/cdh5.13.3/docs/CDH-installation.md

* Download https://s3.amazonaws.com/splice-releases/2.7.0.1843/cluster/parcel/cdh5.13.3/SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel
* Copy it to VM
Execute scp -i tiger.pem C:\splice-machine\SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel ec2-user@host:~/software
* Execute sha1sum SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel | awk '{ print $1 }' > SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel.sha1
* sudo chown SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel
* sudo chown SPLICEMACHINE-2.7.0.1843.cdh5.13.3.p0.170-el7.parcel.sha1
* sudo cp them to /opt/cloudera/parcel-repo
* sudo service cloudera-scm-server restart	
