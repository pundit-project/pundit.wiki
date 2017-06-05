## RabbitMQ Installation & Configuration on a pundit-agent host

## Installation
```terminal
yum install [?package name]
```

## Setting up the Rabbit MQ server
1. Open port 5672 (not needed if PuNDIT-Agent is deployed on the perfSonar node).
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
rabbitmqctl set_permissions -p / [user_id] "." "." ".*"
rabbitmqctl set_user_tags [user_id] administrator
service rabbitmq-server restart
```

IF the perfSonar and the PuNDIT Agent are on the same host:
No new credential needs to be created. However, it is still recommended that the default password for guest be changed. See below.

FOR BOTH CASES:

From the official RabbitMQ website:
> https://www.rabbitmq.com/access-control.html
> It is advisable to delete the guest user or change the password to something private, particularly if your broker is accessible publicly.

4. Creating a new exchange.
TODO

5.


## Testing the installed RabbitMQ server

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



