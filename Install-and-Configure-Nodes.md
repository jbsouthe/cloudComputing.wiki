# Installing the cloud servers

The steps to install are first to install open stack, then cloud foundary, then bosh

## before you start

Do these steps before you start to help you ensure it all works

### disable iptables firewalls on all nodes

    sudo systemctl stop iptables.service
    sudo systemctl disable iptables.service

## open stack

Using the documentation provided at https://docs.openstack.org/newton/install-guide-rdo/index.html

### Install NTP daemon on node1

    sudo yum install chrony

configure it to allow all the other nodes to sync clock from node1, let everyone wander at the rate of node1

### Install open stack by running the following commands, on every node

    sudo yum install centos-release-openstack-newton
    sudo yum upgrade #(note: if this includes a new kernel then reboot to activate)
    sudo yum install python-openstackclient
    sudo yum install openstack-selinux

### install mariadb on node1 for config management

on node1 only, install a mariadb instance for cluster management, this may or may not be a service for any apps, it is principally for the cluster

    sudo yum install mariadb mariadb-server python2-PyMySQL
    sudo systemctl enable mariadb.service
    sudo systemctl start mariadb.service
    mysql_secure_installation

### install message queue server on node1

    sudo yum install rabbitmq-server
    sudo systemctl enable rabbitmq-server.service
    sudo systemctl start rabbitmq-server.service
    sudo rabbitmqctl add_user openstack ecsadm1n
    sudo rabbitmqctl set_permissions openstack ".*" ".*" ".*"

### install memcached on node1

    sudo yum install memcached python-memcached

edit /etc/sysconfig/memcached and change 127.0.0.1 to 192.168.1.211 which is node1's IP address

start memcached:

    sudo systemctl enable memcached.service
    sudo systemctl start memcached.service

## Install Identity service on node1

https://docs.openstack.org/newton/install-guide-rdo/keystone-install.html

This is straight forward, had to troubleshoot a bit, turns out the only change needed was IP address of controller instead of hostname in /etc/httpd/conf/httpd.conf for ServerName directive because node1 isn't in DNS everything else was pretty straight forward. used ecsadm1n as all passwords except the keystone database user which I just left as the capital default password in config instructions.

I also created the demo project and user, we need to follow these instructions as the "admin" userid to make projects, users, and assign users to projects: https://docs.openstack.org/newton/install-guide-rdo/keystone-users.html

## Install Image Service on node1

https://docs.openstack.org/newton/install-guide-rdo/glance-install.html

glance user password in open stack is set to ecsadm1n, otherwise just followed the instructions.

## Install Compute Service on node1

https://docs.openstack.org/newton/install-guide-rdo/nova-controller-install.html

followed basic instructions and set the nova user password to ecsadm1n, some of the config changes were not intuitive, but everything begins to follow a certain cadence and config went quickly.

### create a compute node on node2, and node3

Our goal here is a pretty simple image to run services and roboweb with tomcat, so I made a super simple image using the instructions found at https://docs.openstack.org/newton/install-guide-rdo/nova-compute-install.html. Make sure to follow these instructions completely and read the description for each section before moving on. Why this isn't configured like they instruct out of the box is beyond me. Without these instructions I doubt many teams could get this up and running based on the defaults.


## Install Network Service on node1

following instructions here: https://docs.openstack.org/newton/install-guide-rdo/neutron-controller-install.html

Some of this may get fun, so I will be more verbose in this section where possible. Some of these notes may not make sense when you first read them, but a certain amount of network knowledge is assumed. We are configuring option 2 which is a little more tricky but allows us to create private networks internal to the cluster. shared secret is "secret"

### install Network Service on compute nodes 2 and 3

follow option 2 instructions here: https://docs.openstack.org/newton/install-guide-rdo/neutron-compute-install.html

