The default configuration of MySQL on your distribution may cause PuNDIT to not work properly.

Some distribution disable MySQL network by default. Make sure the server can be accessed through the network, by commenting out the following option if present.

    # skip-networking


The default buffer pool for innodb is just 8MB. Make sure to increase the size. For example:

    innodb_buffer_pool_size=1G