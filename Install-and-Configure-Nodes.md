# Installing the cloud servers

The steps to install are first to install open stack, then cloud foundary, then bosh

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

