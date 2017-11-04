***NOTE: We are no longer using Openstack, so these commands are not currently relevant to our application.***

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

### Install Identity service on node1

https://docs.openstack.org/newton/install-guide-rdo/keystone-install.html

This is straight forward, had to troubleshoot a bit, turns out the only change needed was IP address of controller instead of hostname in /etc/httpd/conf/httpd.conf for ServerName directive because node1 isn't in DNS everything else was pretty straight forward. used ecsadm1n as all passwords except the keystone database user which I just left as the capital default password in config instructions.

I also created the demo project and user, we need to follow these instructions as the "admin" userid to make projects, users, and assign users to projects: https://docs.openstack.org/newton/install-guide-rdo/keystone-users.html

### Install Image Service on node1

https://docs.openstack.org/newton/install-guide-rdo/glance-install.html

glance user password in open stack is set to ecsadm1n, otherwise just followed the instructions.

### Install Compute Service on node1

https://docs.openstack.org/newton/install-guide-rdo/nova-controller-install.html

followed basic instructions and set the nova user password to ecsadm1n, some of the config changes were not intuitive, but everything begins to follow a certain cadence and config went quickly.

### create a compute node on node2, and node3

Our goal here is a pretty simple image to run services and roboweb with tomcat, so I made a super simple image using the instructions found at https://docs.openstack.org/newton/install-guide-rdo/nova-compute-install.html. Make sure to follow these instructions completely and read the description for each section before moving on. Why this isn't configured like they instruct out of the box is beyond me. Without these instructions I doubt many teams could get this up and running based on the defaults.


### Install Network Service on node1

following instructions here: https://docs.openstack.org/newton/install-guide-rdo/neutron-controller-install.html

Some of this may get fun, so I will be more verbose in this section where possible. Some of these notes may not make sense when you first read them, but a certain amount of network knowledge is assumed. We are configuring option 2 which is a little more tricky but allows us to create private networks internal to the cluster. shared secret is "secret"

### install Network Service on compute nodes 2 and 3

follow option 2 instructions here: https://docs.openstack.org/newton/install-guide-rdo/neutron-compute-install.html

### Launch an instance: 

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

## Bosh

[Create the required instance flavors for Cloud Foundry](https://docs.cloudfoundry.org/deploying/openstack/required-flavors.html)

    openstack flavor create m1.small --id 1 --ram 2048 --disk 20 --vcpus 1
    openstack flavor create m1.medium --id 2 --ram 4096 --disk 40 --vcpus 1
    openstack flavor create m1.large --id 3 --ram 8192 --disk 80 --vcpus 1
    openstack flavor create m1.xlarge --id 4 --ram 16384 --disk 160 --vcpus 1

[Create a keypair for bosh - this is used to access the created server](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/keypair.html). The private RSA key is stored in bosh.pem.

    openstack keypair create bosh

Create a [security group](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/security-group.html) for bosh

    openstack security group create bosh

Create [these security rules](https://bosh.io/docs/init-openstack.html) for the bosh security group

    openstack security group rule create --src-ip 0.0.0.0/0 --dst-port 22 --protocol tcp --ingress --ethertype IPv4 bosh
    openstack security group rule create --src-ip 0.0.0.0/0 --dst-port 6868 --protocol tcp --ingress --ethertype IPv4 bosh
    openstack security group rule create --src-ip 0.0.0.0/0 --dst-port 25555 --protocol tcp --ingress --ethertype IPv4 bosh
    openstack security group rule create --src-ip 0.0.0.0/0 --protocol tcp --egress --ethertype IPv4 bosh
    openstack security group rule create --src-ip ::/0 --protocol tcp --egress --ethertype IPv6 bosh
    openstack security group rule create --src-group bosh --dst-port 1:65535 --protocol tcp --ingress --ethertype IPv4 bosh

Install bosh CLI from [https://bosh.io/docs/cli-v2.html](https://bosh.io/docs/cli-v2.html)

Do NOT install it via `gem` - that version is bosh CLI v1, not CLI v2

Run the following commands to set up bosh's permissions and prerequisites:

    chmod +x ~/Downloads/bosh-cli-*
    sudo mv ~/Downloads/bosh-cli-* /usr/local/bin/bosh
    sudo yum install gcc gcc-c++ ruby ruby-devel mysql-devel postgresql-devel postgresql-libs sqlite-devel libxslt-devel libxml2-devel patch openssl
    gem install yajl-ruby

Create an environment for your Bosh Director deployment

    mkdir bosh-1
    cd bosh-1
    git clone https://github.com/cloudfoundry/bosh-deployment
    mv bosh.pem bosh-1/bosh-deployment

NOTE: I did not execute the below command yet! Some of these values (az) are using the [placeholder values provided in the documentation](https://bosh.io/docs/init-openstack.html), we need to replace these with the correct values which I don't know.

[Deploy the Bosh Director](https://bosh.io/docs/init-openstack.html) (See more info about the `bosh create-env` command [here](https://bosh.io/docs/cli-v2#create-env))

    bosh create-env bosh-deployment/bosh.yml \
        --state=state.json \
        --vars-store=creds.yml \
        -o bosh-deployment/openstack/cpi.yml \
        -v director_name=bosh-1 \
        -v internal_cidr=192.168.1.0/24 \
        -v internal_gw=192.168.1.1 \
        -v internal_ip=192.168.1.6 \
        -v auth_url=http://192.168.1.211:35357/v3 \
        -v default_key_name=bosh \
        -v default_security_groups=[bosh] \
        -v net_id=aefbd984-933a-496f-853c-3ce5ffa26548 \
        -v openstack_password=ecsadm1n \
        -v openstack_username=admin \
        -v openstack_domain=default \
        -v openstack_project=service \
        -v private_key=bosh.pem \
        -v region=RegionOne
        -v az=test

Returns error:

    CPI 'create_stemcell' method responded with error: CmdError{"type":"Bosh::Clouds::CloudError","message":"Unable to connect to the OpenStack Image Service API: Expected([201]) \u003c=\u003e Actual(401 Unauthorized)\nexcon.error.response\n  :body          =\u003e \"{\\\"error\\\": {\\\"message\\\": \\\"The request you have made requires authentication.\\\", \\\"code\\\": 401, \\\"title\\\": \\\"Unauthorized\\\"}}\"\n  :cookies       =\u003e [\n  ]\n  :headers       =\u003e {\n    \"Content-Length\"         =\u003e \"114\"\n    \"Content-Type\"           =\u003e \"application/json\"\n    \"Date\"                   =\u003e \"Sat, 07 Oct 2017 19:32:41 GMT\"\n    \"Server\"                 =\u003e \"Apache/2.4.6 (CentOS) mod_wsgi/3.4 Python/2.7.5\"\n    \"Vary\"                   =\u003e \"X-Auth-Token\"\n    \"WWW-Authenticate\"       =\u003e \"Keystone uri=\\\"http://192.168.1.211:35357\\\"\"\n    \"x-openstack-request-id\" =\u003e \"req-439e0b79-a340-496e-96d3-a35992d9a316\"\n  }\n  :host          =\u003e \"192.168.1.211\"\n  :local_address =\u003e \"192.168.1.211\"\n  :local_port    =\u003e 46784\n  :path          =\u003e \"/v3/auth/tokens\"\n  :port          =\u003e 35357\n  :reason_phrase =\u003e \"Unauthorized\"\n  :remote_ip     =\u003e \"192.168.1.211\"\n  :status        =\u003e 401\n  :status_line   =\u003e \"HTTP/1.1 401 Unauthorized\\r\\n\"\n. Check task debug log for details.","ok_to_retry":false}
