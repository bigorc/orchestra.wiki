# Initial Settings 
Orchestra used Apache Shiro for authentication and authorization. An initial user "admin" with default password "admin" and default role "admin" have to be set when installing orchestra mysql db.
## Setting initial admin password
You can add your own default users, roles, permissions etc., or changed the default admin password. The password stored in database is encrypted by shiro. Hash algorithm parameters can be changed in the "shiro.ini" file. You can generate the password hash by running,<br/>
`bin/orchestra encrypt $password`<br/>
The command has to be run on hosts that the shiro.ini is within classpath, typically on the orchestra server.