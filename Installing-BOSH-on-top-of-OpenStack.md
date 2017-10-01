[Create the required instance flavors for Cloud Foundry](https://docs.cloudfoundry.org/deploying/openstack/required-flavors.html)

    openstack flavor create m1.small --id 1 --ram 2048 --disk 20 --vcpus 1
    openstack flavor create m1.medium --id 2 --ram 4096 --disk 40 --vcpus 1
    openstack flavor create m1.large --id 3 --ram 8192 --disk 80 --vcpus 1
    openstack flavor create m1.xlarge --id 4 --ram 16384 --disk 160 --vcpus 1

[Create a keypair for bosh - this is used to access the created server](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/keypair.html). The private RSA key is stored in bosh.pem.

    openstack keypair create bosh

Create a [security group](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/security-group.html) for bosh

    openstack security group create bosh

Create [these security rules](https://bosh.io/docs/init-openstack.html for the bosh security group

    openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 22 --protocol tcp --ingress --ethertype IPv4 --description "SSH access from CLI"
    openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 6868 --protocol tcp --ingress --ethertype IPv4 --description "BOSH Agent access from CLI"
    openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 25555 --protocol tcp --ingress --ethertype IPv4 --description "BOSH Director access from CLI"
    openstack security group rule create --remote-ip 0.0.0.0/0 --protocol tcp --egress --ethertype IPv4
    openstack security group rule create --remote-ip ::/0--protocol tcp --egress --ethertype IPv6
    openstack security group rule create --remote-group bosh --dst-port 1-65535 --protocol tcp --ingress --ethertype IPv4 --description "Management and data access"
    