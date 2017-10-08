# We did a simple install to just get it working for the midterm target

A bit of an inventory:

* Node1 is running apache httpd listening on port 8080 and redirecting traffic to the other nodes on the same
* Node2 is running cloud foundry with bosh-lite development version and apache tomcat with robocode
* Node5 is like node2
* Node8 is running mysql for the robocode database root/root

## Node1

### Apache httpd config

    <Proxy balancer://roboweb>
        BalancerMember http://192.168.1.212:8080/roboweb/
        BalancerMember http://192.168.1.215:8080/roboweb/
        ProxySet lbmethod=bytraffic
    </Proxy>
    
    ProxyPass "/roboweb/"  "balancer://roboweb/"
    ProxyPassReverse "/roboweb/"  "balancer://roboweb/"

## Node2 and Node5

### Cloud Foundry and Bosh Lite 

TODO

nat network interface with ip address range 192.168.5.0/24 
nat port forward note: 192.168.1.2##:8080 -> 192.168.5.1:8080 on each node running the app

BoshLite director ip address is 192.168.56.100

```
bosh -e 192.168.56.100 -d cf deploy cf-deployment.yml \
    -o operations/bosh-lite.yml \
    --vars-store deployment-vars.yml \
    -v system_domain=bosh-lite.com
```

## Node 8

### Mysql

We installed mariaDB here using yum, and installed the robocode database schema with access to root by password root from % but no password everywhere else

We also updated the location column of the database to remove the C:\stuff with the following SQL:

    mysql> update robot set filepath = substr(filepath,20);
    Query OK, 43 rows affected (0.08 sec)
    Rows matched: 43  Changed: 43  Warnings: 0
