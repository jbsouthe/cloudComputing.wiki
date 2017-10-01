[Create the required instance flavors for Cloud Foundry](https://docs.cloudfoundry.org/deploying/openstack/required-flavors.html)

    openstack flavor create m1.small --id 1 --ram 2048 --disk 20 --vcpus 1
    openstack flavor create m1.medium --id 2 --ram 4096 --disk 40 --vcpus 1
    openstack flavor create m1.large --id 3 --ram 8192 --disk 80 --vcpus 1
    openstack flavor create m1.xlarge --id 4 --ram 16384 --disk 160 --vcpus 1