# CRUD operations
## User Management
Orchestra used apache shiro as the authentication framework. The configuration file is conf/shiro.ini.<br/> Only users with "admin" role can manage user accounts. Check the conf/client.conf configuration file. You can set "username" and "password" properties. if they are not set in the client.conf file, orchestra will prompt for input.
### List users
`bin/orchestra user list`<br/>
### Create a user
`bin/orchestra user create user1 --password $password`<br/>
### List a single user
`bin/orchestra user get user1`<br/>
### Change the password of a user
`bin/orchestra user update user1 --password $password`<br/>
### Delete a user
`bin/orchestra user delete user1`<br/>
## Role Management
### List roles
`bin/orchestra role list`
### Create a role
Create an "openstack" role that has permissions to operate on three clients, "controller", "network" and "compute1".<br/>
`bin/orchestra role create openstack --permission controller network compute1`<br/>
### Get a role
`bin/orchestra role get openstack`<br/>
### Add permission to a role
`bin/orchestra role update openstack --add --permission compute2`<br/>
### Remove permission from a role
`bin/orchestra role update openstack --remove --permission compute2`
## User Role Relationship Management
### List roles of users
`bin/orchestra userrole list`
### Add role to a user
`bin/orchestra userrole add user1 openstack`
### Remove role from a user
`bin/orchestra userrole rm user1 openstack`
### Check if a user has a role
`bin/orchestra userrole get user1 openstack`
## Client Management
Besides user authentication, the host machine running orchestra client also need to be authenticated. <br/>
### Install the current host machine as an orchestra client.
`bin/orchestra client install`
### Uninstall the current host machine as an orchestra client.
`bin/orchestra client uninstall`