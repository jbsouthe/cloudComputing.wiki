# Deploying Cloud Foundry

Literally just follow [this guide](https://banck.net/2017/03/deploying-cloud-foundry-virtualbox-using-bosh-cli-v2/), replacing the directories he uses with your own. I set the bosh-deployment, cf-deployment, and vbox directories inside a directory called workspace_temp.

# Deploying a Hello World Tomcat App on Cloud Foundry (using [this blog post](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html))

Follow [these](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html) instructions. I am currently running through this blog post in the directory `~/workspace_temp/apache-tomcat`.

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

I don't know how to view the program. The [`VCAP_APP_PORT`](https://docs.run.pivotal.io/devguide/deploy-apps/environment-variable.html#PORT) is 8080 (defined in `bin/catalina.sh`). I assume we would go to `https://192.168.1.1/8080/Servlet3`, but that doesn't work. Recall that 192.168.1.1 is the [gateway IP](https://github.com/jbsouthe/cloudComputing/wiki/Install-and-Configure-Nodes) to our Bosh director.

# Deploying Roboweb on Cloud Foundry

Just follow the above instructions, but in `~/cloudComputing/apache-tomcat-7.0.81` instead.

I have already done so. To deploy Roboweb on Cloud Foundry, simply run `cf push` in `/home/admin/cloudComputing/apache-tomcat-7.0.81/webapps/ROOT`.