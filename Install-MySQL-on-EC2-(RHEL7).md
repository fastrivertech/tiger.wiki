Assume all the installation needed artifacts are first downloaded in a staging area:
e.g. /home/ec2-user/software

1. Download msql community server 8.0 YUM repository RPM:
   * URL: https://centos.pkgs.org/7/mysql-8.0-x86_64/mysql80-community-release-el7-1.noarch.rpm.html
   * rpm file:  mysql80-community-release-el7-2.noarch.rpm
2. Install the yum repository:
   * sudo yum localinstall -y mysql80-community-release-el7-2.noarch.rpm
   * this is not the mysqld but the yum repository for mysqlserver rpm download/install
3. Install mysql from yum repository:
   * Also can refer to MySQL Dev instructions: https://dev.mysql.com/doc/mysql-repo-excerpt/5.6/en/linux-installation-yum-repo.html
   * sudo yum install mysql-community-server
4. Start mysqld:
   * sudo service mysqld start
5. Get the initial root user password from /var/log/mysqld.log:
   * sudo cat /var/log/mysqld.log | grep "temporary password"
   * the server log excerpt containing the password looks like below:
> ...
> .0.15) initializing of server in progress as process 29316
> 2019-03-30T02:08:10.199207Z 5 [Note] [MY-010454] [Server] A temporary password is gene\
> rated for root@localhost: zLOmzjdji1<-
> ....
6. Login to mysql CLI:
   * Check mysqld status, e.g. shell> sudo service mysqld status
   * sudo su - switch to linux root (or sudo every command that need role elevation)
   * sudo mysql -u root -p <the temp passwd>
7. In mysql CLI, do the following:

