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