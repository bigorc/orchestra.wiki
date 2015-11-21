# Quick Start
## Hello World!
Create hello.json with your favorite editor.<br/>
`{"stateMachine":"cmd", "sm_args": "echo Hello World!"}`<br/>
<br/>
Run hello.json with the command,<br/>
`bin/orchestra ro run hello.json`<br/>
<br/>
In orchestra, the hello.json is called a ro, resource object.<br/>
You should see something like,<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - echo Hello World!`<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - Hello World!`<br/>