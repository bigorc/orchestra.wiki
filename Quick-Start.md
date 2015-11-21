# Hello World!
Create hello.json with your favorite editor.<br/>
`{"stateMachine":"cmd", "sm_args": "echo Hello World!"}`<br/>
<br/>
In orchestra, the hello.json is called a ro, resource object. Run the resource object with the command,<br/>
`bin/orchestra ro run hello.json`<br/>
<br/>
You should see something like this,<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - echo Hello World!`<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - Hello World!`<br/>
# Run resource objects on a remote client
