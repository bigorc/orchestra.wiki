# Introduction
Orchestra intends to be a secure and reliable cloud orchestration framework. It uses zookeeper to coordinate operations of a distributed cloud environment. The communication between orchestra hosts, including the zookeeper server, are all secured by SSL.
# Installation Guide
## Install from source files
### Download and compile source files
Download source files from github<br />
`git clone https://github.com/bigorc/orchestra.git`<br />
`cd orchestra`<br />
<br />
Some packages are needed to compile and run orchestra. Mysql and Mongodb servers are needed only for the orchestra server.<br/>
`apt-get install ant openjdk-7-jdk jsvc mysql-server mongodb-server`<br/>
<br/>
Compile the project<br/>
`ant compile`<br />
### Start zookeeper server
Orchestra uses ssl to secure communication between orchestra hosts(servers and clients) and zookeeper servers. The version of zookeeper server has to be 3.5.1 or above. You can get it from here. <br/>
[zookeeper-3.5.1-alpha](http://zookeeper.apache.org/doc/r3.5.1-alpha/)<br/> 
The zookeeper servers have to be set up according to the <br/>
[Zookeeper SSL User Guide](https://cwiki.apache.org/confluence/display/ZOOKEEPER/ZooKeeper+SSL+User+Guide)<br/>
<br/>
The next step is to compile orchesra's customized zookeeper authentication provider, and copy the provider's jar and its dependent jar files to zookeeper's lib directory.<br/>
`ant auth-jar`<br/>
`cp dist/lib/auth-provider.jar $zookeeper_lib_dir`<br/>
`cp lib/httpclient-4.3.5.jar $zookeeper_lib_dir`<br/>
`cp lib/shiro-core-1.2.3.jar $zookeeper_lib_dir`<br/>
### Configure mysql server
Create orchestra database and users on mysql.<br/>
`mysql -uroot`<br/>
`mysql>create database orchestra character set utf8 collate utf8_bin;`<br/>
`mysql>grant all privileges on orchestra.* to orchestra@localhost identified by 'orchestra';`<br/>
<br/>
Import initial schema and data.<br/>
`mysql -uorchestra -porchestra orchestra < db/orchestra.sql`<br/>

Edit conf/server.conf<br/>
`mysql.username = orchestra`<br/>
`mysql.password = orchestra`<br/>
`mysql.url = jdbc:mysql://localhost:3306/orchestra`<br/>
### Configure mongodb
Edit db/mongodb.sh to change mongodb user and password. Then add authentication to orchestra database in Mongodb<br/>
`bash db/mongodb.sh`<br/>
<br/>
Edit conf/server.conf<br/>
`mongodb.host=$mongodb_host`<br/>
`mongodb.port=$mongodb_port`<br/>
`mongodb.user=$mongodb_user`<br/>
`mongodb.password=$mongodb_password`<br/>
### Start server
`bin/orchestra-server`<br />
### Start client
The client configuration file, conf/client.conf, contains the admin password. The default password is admin. You can change it later by running `bin/orchestra user update --password NEW_PASSWORD`<br/>
<br/>
Before starting the orchestra client, certificates ,apikeys and client db account have to be generated and installed on the client host. Zookeeper watchers and dirs have to be created on zookeeper servers. These are all done by the install command.<br/>
`bin/orchestra client install`<br/>
`bin/orchestra start-daemons`<br/>
# Quick Start
## Hello World!
## Install from packages
Right now orchestra only supports ubuntu. You can type<br/>
`ant compile package`<br/>
and <br/>
`apt-get install jsvc openjdk-7-jre ntp`<br/>
`dpkg -i dist/orchestra.deb`<br/>

## Start orchestra server
`bin/orchestra-server` or if you installed orchestra from the deb packages,<br/>
`cp /etc/orchestra/server.conf.example /etc/orchestra/server.conf`<br/>
`service orchestra-server start` 

## Install orchestra client
### Install package
Build orchestra client jar file<br/>
`ant client-jar`<br/>
Copy orchestra client jar file to the orchestra client host.<br/>
`scp dist/orchestra-client.jar $orchestra_client:`<br/>
Logon to the orchestra client host, and<br/>
`apt-get install jsvc openjdk-7-jre`<br/>
`dpkg -i orchestra-client.jar`<br/>
### Install orchestra client
`cp /etc/orchestra/client.conf.example /etc/orchestra/client.conf`<br/>
`orchestra client install`<br/>
`service orchestra-client start`<br/>