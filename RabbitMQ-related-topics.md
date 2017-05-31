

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
>> https://github.com/rabbitmq/erlang-rpm
No repository is available for this option.

Installing Erlang from EPEL repository is also an option.
>> https://www.rabbitmq.com/install-rpm.html

*According to the official RabbitMQ team:
>> https://www.rabbitmq.com/which-erlang.html
RabbitMQ requires that the same major and minor version of Erlang is used across all cluster nodes (e.g. 19.2.x). RabbitMQ will check for protocol versions of Erlang and its distributed libraries when a node joins a cluster, refusing to cluster if there's a potentially incompatible combination detected.
It is highly recommended that all nodes use exactly the same version of Erlang.

### RabbitMQ server 3.6.x
Available from the official website
>> https://www.rabbitmq.com/install-rpm.html