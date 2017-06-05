

## RabbitMQ Related Topics


### Relevant packages needed:
#### - for perfSONAR Node
* Pika (0.10.0) is included with the perfSonar package.
#### - for PuNDIT Agent
* Pika version 0.9.6 or higher.
* Erlang (version R16B03??? or higher for RabbitMQ 3.6.x).
* RabbitMQ server 3.6.x.
* the Perl RabbitMQ client ???
#### - PuNDITC Central Server
* Erlang (version R16B03??? or higher for RabbitMQ 3.6.x).
* RabbitMQ server 3.6.x. 

### Where to get the packages?
#### Pika
It's the RabbitMQ Python client. Version 0.9.6 or higher required.
Available from from EPEL x86_64 repository for CentOS 7???.
https://centos.pkgs.org/7/epel-x86_64/python2-pika-0.10.0-9.el7.noarch.rpm.html

#### Erlang
RabbitMQ requires Erlang to run and the official RabbitMQ team provides RPM packages for a zero-dependency/simplified version of Erlang/OTP.
> https://github.com/rabbitmq/erlang-rpm
No repository is available for this option.

Installing Erlang from EPEL repository is also an option.
> https://www.rabbitmq.com/install-rpm.html

*According to the official RabbitMQ team:
> https://www.rabbitmq.com/which-erlang.html
RabbitMQ requires that the same major and minor version of Erlang is used across all cluster nodes (e.g. 19.2.x). RabbitMQ will check for protocol versions of Erlang and its distributed libraries when a node joins a cluster, refusing to cluster if there's a potentially incompatible combination detected.
It is highly recommended that all nodes use exactly the same version of Erlang.

### RabbitMQ server 3.6.x
Available from the official website
> https://www.rabbitmq.com/install-rpm.html


## Setting up the RabbitMQ server after installation
1. Open port 5672 (not needed if PuNDIT agent is deployed on the perfSonar node).
```sh
iptables -I INPUT 4 -p tcp --dport 5672 -j ACCEPT
```
(Optional) To use rabbitmqctl web-ui, open port 15672 as well.
Access the web-ui at http://ip address:15672

2. Start rabbitmq-server.
```sh
service rabbitmq-server start
```

3. Create a new credential.
IF the PuNDIT agent is deployed on a separate machine:
```sh
rabbitmqctl add_user [user_id] [user password]
rabbitmqctl set_user_tags [user_id] [user password]
```

IF the perfSonar and the PuNDIT Agent are on the same host:
No new credential needs to be created. However, it is still recommended that the default password for guest be changed. See below.

FOR BOTH CASES:

From the official RabbitMQ website:
> https://www.rabbitmq.com/access-control.html
> It is advisable to delete the guest user or change the password to something private, particularly if your broker is accessible publicly.



### Sending/and receiving data to/and from a local RabbitMQ server
> https://www.rabbitmq.com/tutorials/tutorial-one-python.html

### Sending data to a remote RabbitMQ server
```python
#!/usr/bin/env python
import pika
parameters = pika.URLParameters("amqp://id:passwd@host ip:5672/")
connection = pika.BlockingConnection(parameters)
channel = connection.channel()
```

### using pscheduler archiver to send data to a remote RabbitMQ server
Refer to:
> https://github.com/perfsonar/pscheduler/wiki/Archivers
1. configure a json file with the RabbitMQ server info.
'''json
{
    "archiver": "rabbitMQ",
    "data": {
        "_url": "amqp://::hostip:/",
        "routing-key": "perfsonar",
        "template": {
            "type": "trace",
            "format": "pscheduler",
            "message": ""
        }
        "retry-policy": [
            { "attempts": 5,  "wait": "PT1S" },
            { "attempts": 5,  "wait": "PT3S" }
        ]
    }
}
'''
2. 
```sh
pscheduler task --archive @/usr/share/pscheduler/default.json trace --dest www.perfsonar.net
```



