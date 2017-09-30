# Lab Environment Overview

The lab environment is made up of 8 physical servers in ECSS 3.217 connected on a private segment with a NAT router for access to the outside network.

## Firewall information
The Network Segment is 192.168.1.0/24 and the servers are named node1 - node8

The Firewall NAT Router is 192.168.1.1 on the inside segment and externally as 10.176.68.186 The userid is admin and the password is "password" for administration from the internal segment.

Here are the current port forward rules configured:

|External Port|Internal Address|InternalPort|Description|
|-------------|----------------|------------|-----------|
|2222| 192.168.1.221| 22| SSH Access to node1 for all our work|
|2223| 192.168.1.205| 22| SSH Access to node2 for all our work|

### Connecting to node1 from home

To get into node1 from home you need to first connect to either the UTD VPN network, or ssh into csgrads1.utdallas.edu with your Netid and password. Windows users can use putty, you just need to point to the IP address and port. Mac OS X and linux users can simply ssh for example, with my Netid:

    ssh -l jbs130430 csgrads1.utdallas.edu

Then once inside a UTD host or network with VPN you can connect through the firewall router:

ssh -l admin 10.176.68.186 -p 2222

## Lab Hosts

The following hosts are configured on the lab network for our use:

|Hostname|IP Address|Notes|
|-----------|-----------|-----------------------------------|
|node1| 192.168.1.211|Admin port 2222 ssh, Master Cluster Node|
|node2| 192.168.1.212|Compute Node, port 2223 ssh|
|node3| 192.168.1.213|Missing, lost, perhaps stolen|
|node4| 192.168.1.214|TBD|
|node5| 192.168.1.215|Compute Node|
|node6| 192.168.1.216|Yielded to another group|
|node7| 192.168.1.217|Yielded to another group|
|node8| 192.168.1.218|MYSQL Test Node, POC Node|

## User ids and Root

Please keep these userids and passwords confidential, they are documented here for us to use, but be careful in sharing this document with others

|Userid|Password|Notes|
|--------|---------|---------------|
|admin|ecsadm1n|Main working ID with full sudo access|
|root|ecsadm1n|root user of system, only use in an emergency|

### Don't login as root, use sudo instead

When requiring privileges to execute a command, please refrain from logging in as root and instead make use of sudo. the admin user has full sudo access on the system, and commands can be executed by simply prepending sudo to the command line:

    sudo id -a

# Copying Files between Nodes

If you need to copy a file on some node X to the node you're currently working on, use the following command:

    scp admin@node#:path/to/file .