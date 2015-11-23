# Hello World!
Create hello.json with your favorite editor.<br/>
```
{
  "stateMachine":"cmd",
  "sm_args": "echo Hello World!"
}
```
<br/>
In orchestra, the hello.json is called a **_resource object_**, or **ro**. Run the _resource object_ with the command,<br/>
`bin/orchestra ro run hello.json`<br/>
<br/>
You should see something like this,<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - echo Hello World!`<br/>
`2015-11-19 15:15:16 INFO  StateMachine:46 - Hello World!`<br/>
# Remote Hello World!
Modified the hello.json file to add a client attribute.<br/>
`"client": "$clientname"`<br/>
The value of client attribute must be the name of an installed client. The name of an installed client is its hostname. The client machine must have been installed through `orchestra client install` command.<br/>
<br/>
Run hello.json again.<br/>
`bin/orchestra ro run hello.json`<br/>
Open stdout.log file on client orchestra.<br/>
`tailf logs/stdout.log`<br/>
The output should be similar with the local one.
# Container and Blocking
Create a new _ro_, ntp.json.<br/>
```
{
  "type": "container",
  "resources": [
    {
      "stateMachine":"package",
      "sm_args": "ntp",
      "sm_state": "installed",
      "block": "true"
    },
    {
      "stateMachine":"service",
      "sm_args": "ntp",
      "sm_state": "running"
    }
  ]
}
```
Let's first run this _ro_, then get familiar with concepts involved.<br/>
`bin/orchestra ro run ntp.json`<br/>
The ntp.json _ro_ first install package ntp on local machine, then start the ntp service.<br/>
<br/>
Every _ro_ should have a "type" attribute. If the "type" attribute is ommited, then it's considered general _ro_. A general _ro_ must have a "stateMachine" attribute.<br/>
## Resources and State Machines
A resource could be a package, a service, a configuration file, a line in a file etc. A _ro_ is used by orchestra to manage resources. A _ro_ should always have a desired state. Orchestra is responsible to bring the resource to the desired state when running ros.<br/>
<br/>
General _ros_ are a kind of _ro_ that uses state machines to manage states. In orchestra, state machines are excutables reside in the _sm_ director. Right now, they are mostly written in bash, but they could be written in python, ruby, c or any other languages as well. "stateMachine" attribute must be the executable's file name as value. "sm_args" is the arguments, seperated by space, passed to it. "sm_state" is the desired state of the resource.
## Container
_Resource objects_ can be nested. The container type of _ro_ is used as a container of other _ros_. The container _ro_ should contain a "resources" attribute. The value of the "resources" attribute should be an array of _ros_.  _Ros_ in a container is usually executed in the sequence they are specified.<br/>
<br/>
## Blocking and Non-blocking
_Resource objects_ can be executed in two modes, blocking and non-blocking. When the _ro_ contains a "block" attribute that's "true", it's executed in a blocking mode by Orchestra. Otherwise, it's executed in non-blocking mode.