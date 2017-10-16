# Deploying Cloud Foundry

Literally just follow [this guide](https://banck.net/2017/03/deploying-cloud-foundry-virtualbox-using-bosh-cli-v2/), replacing the directories he uses with your own. I set the bosh-deployment, cf-deployment, and vbox directories inside a directory called workspace_temp.

# Deploying an App on Cloud Foundry (using official documentation)

**I recommend skipping this section, the next section is better. Come back to this one if you decide that you would rather look at the official documentation than a well-written blog post.**

To deploy our app, we need to have Robocode on our node (currently, it is in `~/workspace_temp/cloudComputing` on node5). We then need to create a manifest.yml file in the previously mentioned directory. Details can be found [here](https://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html).

Once your manifest is created, navigate to the cloudComputing directory and run `cf push`. Then, if everything works out, the app will be deployed. You should then be able to access Robocode from http://cloud-computing.api.bosh-lite.com/.

However, everything clearly is not working out. Currently, I get the below error:

    ERROR Finalize failed with exception #<RuntimeError: No container can run this application. Please ensure that you've pushed a valid JVM artifact or artifacts using the -p command line argument or path manifest entry. Information about valid JVM artifacts can be found at https://github.com/cloudfoundry/java-buildpack#additional-documentation. >

Looks like we may need to specify the [Java buildpack](https://docs.cloudfoundry.org/buildpacks/). We may need to [configure this to work with Tomcat](https://github.com/cloudfoundry/java-buildpack/blob/master/docs/container-tomcat.md). Please click the links for more detail.

[This guy](https://developer.ibm.com/answers/questions/11149/can-apache-tomcat-be-deployed-using-cloud-foundry-standalone-framework-in-bluemix.html) says he was able to get a Tomcat app deployed on Cloud Foundry, so we should look into his configuration.

[This link](https://docs.cloudfoundry.org/buildpacks/java/getting-started-deploying-apps/index.html) supposedly is useful for Spring, Grails, or Ratpack, but I don't believe we are using any of those technologies.

# Deploying a Tomcat App on Cloud Foundry (using [this blog post](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html))

Follow [these](http://nanduni.blogspot.com/2016/01/deploying-tomcat-server-in-cloud-foundry.html) instructions. I am currently running through this blog post in the directory `~/workspace_temp/apache-tomcat-7.0.82`.

The tutorial is unclear whether `Servlet3.java` should be located in `~/apache-tomcat-7.0.67/webapps/ROOT/tomcat7` or in `~/apache-tomcat-7.0.67/webapps/ROOT/WEB-INF/classes/tomcat7`. The second makes more sense since we need to use the `web.xml` file in `WEB-INF`, so I'm going with that.

To deploy the application, go to the `~/workspace_temp/apache-tomcat-7.0.82/webapps/ROOT` directory and run `cf push mytomcat`.

If you attempt to run `cf push mytomcat` in the `ROOT` Directory, you may get the following error

    Cannot calculate JVM memory configuration: There is insufficient memory remaining for heap. Memory limit 256M is less than allocated memory 654476K (-XX:ReservedCodeCacheSize=240M, -XX:MaxDirectMemorySize=10M, -XX:MaxMetaspaceSize=75948K, -XX:CompressedClassSpaceSize=15328K, -Xss1M * 300 threads)

To solve this, you have to create a `manifest.yml` file that allocates [at least 1 GB of memory](https://blogs.sap.com/2017/07/25/cloud-foundry-java-buildpack-version-4.3/), as shown below:

    applications:
    - name: mytomcat
      memory: 1024M

Another error you might run into is `bash: bin/startup.sh: No such file or directory`. This is a stupid error that has to do with Cloud Foundry's cache messing up. To fix this, simply run `cf delete mytomcat` and then `cf push mytomcat`.

## How to view the Tomcat application

I don't know how to view the program. The [`VCAP_APP_PORT`](https://docs.run.pivotal.io/devguide/deploy-apps/environment-variable.html#PORT) is 8080 (defined in `bin/catalina.sh`). I assume we would go to `https://192.168.1.1/8080/Servlet3`, but that doesn't work. Recall that 192.168.1.1 is the [gateway IP](https://github.com/jbsouthe/cloudComputing/wiki/Install-and-Configure-Nodes) to our Bosh director.