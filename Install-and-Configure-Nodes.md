We are using the Newton release of Openstack

# Installing the cloud servers

The steps to install are first to install open stack, then cloud foundary, then bosh

## before you start

Do these steps before you start to help you ensure it all works

### admin environment variables

Add this to the .bash_profile and resource:

    export OS_USERNAME=admin
    export OS_PASSWORD=ecsadm1n
    export OS_PROJECT_NAME=admin
    export OS_USER_DOMAIN_NAME=Default
    export OS_PROJECT_DOMAIN_NAME=Default
    export OS_AUTH_URL=http://192.168.1.211:35357/v3
    export OS_IDENTITY_API_VERSION=3


### disable iptables firewalls on all nodes

    sudo systemctl stop iptables.service
    sudo systemctl disable iptables.service

## open stack

Using the documentation provided at https://docs.openstack.org/newton/install-guide-rdo/index.html

### Install NTP daemon on node1

    sudo yum install chrony
    sudo systemctl enable chronyd.service
    sudo systemctl start chronyd.service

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

## Launch an instance: 

configure the first instance on the system following instructions here: https://docs.openstack.org/newton/install-guide-rdo/launch-instance.html#launch-instance

### Configure provider network service

nameservers:

    nameserver 10.176.92.9
    nameserver 10.176.67.9

IP address info for provider network dhcp:

    segment 192.168.1.0/24
    start: 192.168.1.220
    end: 192.168.1.230
    gateway: 192.168.1.1 (this is the router)

command to create this segment:

    openstack subnet create --network provider \
       --allocation-pool start=192.168.1.220,end=192.168.1.230 \
       --dns-nameserver 10.176.92.9 --gateway 192.168.1.1 \
       --subnet-range 192.168.1.0/24 provider


| Field             | Value                                |
|-------------------|--------------------------------------|
| allocation_pools  | 192.168.1.220-192.168.1.230          |
| cidr              | 192.168.1.0/24                       |
| created_at        | 2017-09-23T18:34:21Z                 |
| description       |                                      |
| dns_nameservers   | 10.176.92.9                          |
| enable_dhcp       | True                                 |
| gateway_ip        | 192.168.1.1                          |
| headers           |                                      |
| host_routes       |                                      |
| id                | 8cbbd914-91e5-4066-aa9c-ad70f178e32c |
| ip_version        | 4                                    |
| ipv6_address_mode | None                                 |
| ipv6_ra_mode      | None                                 |
| name              | provider                             |
| network_id        | 5feda223-1ef9-4455-9f6b-1a3b5d83f39c |
| project_id        | 6e057811e4e847878e3a84ebb314e257     |
| project_id        | 6e057811e4e847878e3a84ebb314e257     |
| revision_number   | 2                                    |
| service_types     | []                                   |
| subnetpool_id     | None                                 |
| updated_at        | 2017-09-23T18:34:21Z                 |