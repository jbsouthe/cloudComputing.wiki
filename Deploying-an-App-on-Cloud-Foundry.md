# Deploying a Hello World App on Cloud Foundry

go to `~/workspace/cf-helloworld` and run `cf push`


# Deploying a Hello World Tomcat App on Cloud Foundry (using [this blog post](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html))

## FAST EXPLANATION

go to `/home/admin/workspace/apache-tomcat/webapps/ROOT`

run `cf push`

in your browser, navigate to `mytomcat.bosh-lite.com/servlets/servlet/example`

## LONGER EXPLANATION

I followed [these](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html) instructions in the directory `~/workspace/apache-tomcat`.

The tutorial is unclear whether `Servlet3.java` should be located in `webapps/ROOT/tomcat7` or in `webapps/ROOT/WEB-INF/classes/tomcat7`. The second makes more sense since we need to use the `web.xml` file in `WEB-INF`, so I'm going with that.

To compile `Servlet3.java`, run `javac -cp ~/workspace/cloudComputing/apache-tomcat-7.0.81/lib/servlet-api.jar Servlet3.java`.

To deploy the application, go to the `~/workspace/cloudComputng/apache-tomcat-7.0.81/webapps/ROOT` directory and run `cf push mytomcat`.

You may get the following error

    Cannot calculate JVM memory configuration: There is insufficient memory remaining for heap. Memory limit 256M is less than allocated memory 654476K (-XX:ReservedCodeCacheSize=240M, -XX:MaxDirectMemorySize=10M, -XX:MaxMetaspaceSize=75948K, -XX:CompressedClassSpaceSize=15328K, -Xss1M * 300 threads)

To solve this, you have to create a `manifest.yml` file that allocates [at least 1 GB of memory](https://blogs.sap.com/2017/07/25/cloud-foundry-java-buildpack-version-4.3/), as shown below:

    applications:
    - name: mytomcat
      memory: 1024M

Another error you might run into is `bash: bin/startup.sh: No such file or directory`. This is a stupid error that has to do with Cloud Foundry's cache messing up. To fix this, simply run `cf delete mytomcat` and then `cf push mytomcat`.

## How to view the Tomcat application

https://mytomcat.bosh-lite.com/servlets/servlet/example

# Deploying Robodev on Cloud Foundry

Just follow the above instructions, but in `~/workspace/cloudComputing/apache-tomcat-7.0.81` instead.

I have already done so. To deploy Roboweb on Cloud Foundry, simply run `cf push` in `/home/admin/workspace/cloudComputing/web/common/roboweb`.

https://robodev.bosh-lite.com/roboweb

Make sure you name the app `robodev` (done in the `manifest.yml`). If you don't then our current network setup won't work.

## Create a Security Group for Robodev

In order for robodev to connect to MySQL, you need to create a security group. We have alrady set up this configuration in mysql-asg.json. Run the following commands:

    cf create-security-group local-mysql mysql-asg.json
    cf bind-security-group local-mysql <organization>