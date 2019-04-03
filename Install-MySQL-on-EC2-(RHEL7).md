# YUM RPM REPO INSTALL STEPS:
Assume all the installation needed artifacts are first downloaded in a staging area:
e.g. /home/ec2-user/software

1. Download msql community server 8.0 YUM repository RPM:
   * URL: https://centos.pkgs.org/7/mysql-8.0-x86_64/mysql80-community-release-el7-1.noarch.rpm.html
   * rpm file:  mysql80-community-release-el7-2.noarch.rpm
2. Install the yum repository:
   * shell>sudo yum localinstall -y mysql80-community-release-el7-2.noarch.rpm
   * this is not the mysqld but the yum repository for mysqlserver rpm download/install
3. Install mysql from yum repository:
   * Also can refer to MySQL Dev instructions: https://dev.mysql.com/doc/mysql-repo-excerpt/5.6/en/linux-installation-yum-repo.html
   * shell>sudo yum install mysql-community-server
4. Start mysqld:
   * shell>sudo service mysqld start ... or
   * shell>sudo service mysqld stop ... or
   * shell>sudo service mysqld restart
5. Get the initial root user password from /var/log/mysqld.log:
   * shell>sudo cat /var/log/mysqld.log | grep "temporary password"
   * the server log excerpt containing the password looks like below:
> ...
> .0.15) initializing of server in progress as process 29316
> 2019-03-30T02:08:10.199207Z 5 [Note] [MY-010454] [Server] A temporary password is gene\
> rated for root@localhost: zLOmzjdji1<-
> ....
6. Login to mysql CLI (as root):
   * Check mysqld status, e.g. shell> sudo service mysqld status
   * shell>sudo su - switch to linux root (or sudo every command that need role elevation)
   * shell>sudo mysql -u root -p <the temp passwd>
7. In mysql CLI, do the following:
   * For comprehensive instructions for create user account (allow connect from any host), create DB, grant privileges, etc.
   * Check out: https://dev.mysql.com/doc/refman/8.0/en/resetting-permissions.html
   * Login mysql and connect to mysqld as mysql root user (as detailed in step 6.)
   * Change password for mysql root user: shell>ALTER USER 'root'@'localhost' IDENTIFIED BY 'F@stR1ver@USA';
   * Create another user for admin operations:
   * mysql-cli>CREATE USER 'frt'@'localhost' IDENTIFIED BY 'F@stR1ver@USA';
   * mysql-cli>CREATE USER 'frt'@'%' IDENTIFIED BY 'F@stR1ver@USA';
   * mysql-cli>CREATE DATABASE FHIR_DB;
   * mysql-cli>GRANT ALL PRIVILEGES ON *.* TO 'frt'@'localhost';
   * mysql-cli>GRANT ALL PRIVILEGES ON *.* TO 'frt'@'%';
   * mysql-cli>FLUSH PRIVILEGES;
   * mysql-cli>exit;
8. Login mysql CLI as non root user 'frt': shell>mysql -u frt -p <passwd>
   * mysql-cli>USE FHIR_DB;
   * mysql-cli>CREATE TABLE FHIR_METRICS (PT_KEY VARCHAR(128), PT_RS VARCHAR(1024), PRIMARY KEY PT_KEY);
9. For Comprehensive MySQL Reference: https://dev.mysql.com/doc/refman/8.0/en/

# JDBC Handy Info:
  * URL = jdbc:mysql://ec2-54-245-16-111.us-west-2.compute.amazonaws.com:3306/FHIR_DB?user=frt&password=F@stR1ver@USA
  * USER = frt
  * PASSWORD = F@stR1ver@USA
  * JDBC Driver Class Name: com.mysql.jdbc.Driver
# MySQL 8.0 Authentication Re-Configure For Grafana
  * MySQL 8.0 by default use new authentication plugin "caching_sha2_password"
  * This will make Grafana unhappy when MySQL Datasource added and when you test Data Source by clicking "Save & Test" button - Error: this authentication plugin is not supported
  * To Work around: shell>sudo emacs /etc/my.cnf, and change the below lines:
>   [mysqld]
> ...
> ##Remove leading # to revert to previous value for default_authentication_plugin,
> ##this will increase compatibility with older clients. For background, see:
> ##https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_default_\
> ##authentication_plugin
> default-authentication-plugin=mysql_native_password
> ...
  * Restart mysqld, shell>sudo service mysqld restart
  * Login mysql CLI as mysql root
  * Create a user using native password as authentication method as shown below:
> CREATE USER 'frt2'@'localhost'IDENTIFIED WITH mysql_native_password BY 'F@stR1ver@USA';
> CREATE USER 'frt2'@'%'IDENTIFIED WITH mysql_native_password BY 'F@stR1ver@USA';
> and GRANT PRIVILEGES as shown in previous text...
> and FLUSH PRIVILEGES before exit mysql CLI
  * Verify the user frt2 is the one that is good for use with Grafana:
> mysql> select user, plugin from mysql.user;<br>
> +------------------+-----------------------+<br>
> | user             | plugin                |<br>
> +------------------+-----------------------+<br>
> | demo             | caching_sha2_password |<br>
> | frt              | caching_sha2_password |<br>
> | frt2             | mysql_native_password |<br>
> | mysql.infoschema | caching_sha2_password |<br>
> | mysql.session    | caching_sha2_password |<br>
> | mysql.sys        | caching_sha2_password |<br>
> | root             | caching_sha2_password |<br>
> +------------------+-----------------------+<br>
> 7 rows in set (0.00 sec)<br>

