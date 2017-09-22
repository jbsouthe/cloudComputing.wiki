# Installing the cloud servers

The steps to install are first to install open stack, then cloud foundary, then bosh

## open stack

Using the documentation provided at https://docs.openstack.org/newton/install-guide-rdo/index.html

### Install NTP daemon on node1

   sudo yum install chrony

configure it to allow all the other nodes to sync clock from node1, let everyone wander at the rate of node1

### Install open stack by running the following commands

    sudo yum install centos-release-openstack-newton
    sudo yum upgrade #(note: if this includes a new kernel then reboot to activate)
    sudo yum install python-openstackclient