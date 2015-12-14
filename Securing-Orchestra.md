# Initial Settings 
Orchestra used Apache Shiro for authentication and authorization. An initial user "admin" with default password "admin" and default role "admin" have to be set when installing orchestra mysql db.
## Setting initial admin password
You can add your own default users, roles, permissions etc., or change the default admin password. The password stored in database is encrypted by shiro. Hash algorithm parameters can be changed in the "shiro.ini" file. You can generate the password hash by running,<br/>
`bin/orchestra encrypt $password`<br/>
The command has to be run on hosts that the "shiro.ini" is within classpath, typically on the orchestra server.
## Server side certificates
Orchestra server's private key is in "keystore/serverKey.jks", its trust certificates in "keystore/serverTrust.jks". Default passwords are all "password". You can replace the key and certificate with your own, and the settings are in "conf/server.conf". An example of these settings can be found in "conf/server.conf.example".
## Client side certificates
Orchestra client's private key is stored in "keystore/clientKey.jks", its trust certificates in "keystore/clientTrust.jks". Default passwords are all "password". You can replace the key and certificate with your own, and the settings are in "conf/client.conf". An example of these settings can be found in "conf/client.conf.example". When the client first time try to connect orchestra server, a certificate of the server has to be found in its truststore. If the default "keystore/clientTrust.jks" is not present and "truststore" is not set in "conf/client.conf", the default java truststore will be used. When a new client is created and installed, its private key and certificate are automatically generated. The private key is stored in its keystore. The default keystore is "keystore/clientKey.jks" or pointed in "conf/client.conf". If the keystore is not present, it will be automatically generated.<br/>
<br/>
Only users with "admin" role can create and install new clients.
## Zookeeper security
### Zookeeper server
Orchestra uses a customized zookeeper authentication provider to support authentication and authorization based on Shiro roles. To get zookeeper to work with orchestra, you have to follow steps in [Installation Guide](https://github.com/bigorc/orchestra/wiki#start-zookeeper-server)
### Orchestra client side
Orchestra client need certificates for ssl communication with zookeeper servers. The private key is stored in "keystore/testKeyStore.jks". Certificates are stored in "keystore/testTrustStore.jks". You can change settings in "conf/client.conf".