# Hello World!
Create hello.json with your favorite editor.<br/>
`{"stateMachine":"cmd", "sm_args": "echo Hello World!"}`<br/>
<br/>
In orchestra, the hello.json is called a _resource object_, or ro. Run the _resource object_ with the command,<br/>
`bin/orchestra ro run hello.json`<br/>
<br/>
You should see something like this,<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - echo Hello World!`<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - Hello World!`<br/>
# Remote Hello World!
Modified the hello.json file to add a client attribute.<br/>
`"client": "orchestra"`<br/>
The value of client attribute must be the name of an installed client. The name of an installed client is its hostname. The client machine must have been installed through `orchestra client install` command.<br/>
<br/>
Run hello.json again.<br/>
`bin/orchestra ro run hello.json`<br/>