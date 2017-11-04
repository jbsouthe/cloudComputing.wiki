# Deploying Cloud Foundry

Literally just follow [this guide](https://banck.net/2017/03/deploying-cloud-foundry-virtualbox-using-bosh-cli-v2/), replacing the directories he uses with your own. I set the bosh-deployment, cf-deployment, and vbox directories inside a directory called `~/workspace`.

Here is our Bosh Lite Director Information:

    Name      Bosh Lite Director                    
    UUID      1e807475-9f24-4e35-9f46-6637e9083b88  
    Version   263.4.0 (00000000)                    
    CPI       warden_cpi                            
    Features  compiled_package_cache: disabled      
              config_server: disabled               
              dns: disabled                         
              snapshots: disabled                   
    User      (not logged in)

To deploy a Bosh director:

    bosh create-env bosh-deployment/bosh.yml --state ~/deployments/vbox/state.json -o bosh-deployment/virtualbox/cpi.yml  -o bosh-deployment/virtualbox/outbound-network.yml -o bosh-deployment/bosh-lite.yml -o bosh-deployment/bosh-lite-runc.yml -o bosh-deployment/jumpbox-user.yml --vars-store deployments/vbox/creds.yml  -v director_name="Bosh Lite Director" -v internal_ip=192.168.50.6   -v internal_gw=192.168.50.1   -v internal_cidr=192.168.50.0/24 -v outbound_network_name=NatNetwork


# Deploying a Hello World App on Cloud Foundry

go to `~/workspace/cf-helloworld` and run `cf push`


# Deploying a Hello World Tomcat App on Cloud Foundry (using [this blog post](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html))

## FAST EXPLANATION

go to `/home/admin/workspace/apache-tomcat/webapps/ROOT`

run `cf push`

in your browser, navigate to `mytomcat.bosh-lite.com/servlets/servlet/example`

## LONGER EXPLANATION

I followed [these](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html) instructions in the directory `~/workspace_temp/apache-tomcat`.

The tutorial is unclear whether `Servlet3.java` should be located in `~/apache-tomcat/webapps/ROOT/tomcat7` or in `~/apache-tomcat/webapps/ROOT/WEB-INF/classes/tomcat7`. The second makes more sense since we need to use the `web.xml` file in `WEB-INF`, so I'm going with that.

To compile `Servlet3.java`, run `javac -cp ~/cloudComputing/apache-tomcat-7.0.81/lib/servlet-api.jar Servlet3.java`.

To deploy the application, go to the `~/workspace_temp/apache-tomcat2/webapps/ROOT` directory and run `cf push mytomcat`.

You may get the following error

    Cannot calculate JVM memory configuration: There is insufficient memory remaining for heap. Memory limit 256M is less than allocated memory 654476K (-XX:ReservedCodeCacheSize=240M, -XX:MaxDirectMemorySize=10M, -XX:MaxMetaspaceSize=75948K, -XX:CompressedClassSpaceSize=15328K, -Xss1M * 300 threads)

To solve this, you have to create a `manifest.yml` file that allocates [at least 1 GB of memory](https://blogs.sap.com/2017/07/25/cloud-foundry-java-buildpack-version-4.3/), as shown below:

    applications:
    - name: mytomcat
      memory: 1024M

Another error you might run into is `bash: bin/startup.sh: No such file or directory`. This is a stupid error that has to do with Cloud Foundry's cache messing up. To fix this, simply run `cf delete mytomcat` and then `cf push mytomcat`.

## How to view the Tomcat application

https://mytomcat.bosh-lite.com/servlets/servlet/example

# Deploying Roboweb on Cloud Foundry

Just follow the above instructions, but in `~/workspace/cloudComputing/apache-tomcat-7.0.81` instead.

I have already done so. To deploy Roboweb on Cloud Foundry, simply run `cf push` in `/home/admin/apache-tomcat-7.0.81/webapps/roboweb`.

https://roboweb.bosh-lite.com/roboweb