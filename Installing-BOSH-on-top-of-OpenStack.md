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