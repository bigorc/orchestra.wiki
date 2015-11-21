# CRUD operations
## User Management
Orchestra used apache shiro as the authentication framework. The configuration file is conf/shiro.ini.<br/> Only users with "admin" role can manage user accounts. Check the conf/client.conf configuration file. You can set "username" and "password" properties. if they are not set in the client.conf file, orchestra will prompt for input.
### List users
`bin/orchestra user list`<br/>
### Add a user
`bin/orchestra user create user1 --password $password`<br/>
### List a single user
`bin/orchestra user get user1`<br/>
### Change the password of a user
`bin/orchestra user update user1 --password $password`<br/>
### Delete a user
`bin/orchestra user delete user1`<br/>
## client