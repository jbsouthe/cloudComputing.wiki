# Deploying Cloud Foundry

Literally just follow [this guide](https://banck.net/2017/03/deploying-cloud-foundry-virtualbox-using-bosh-cli-v2/), replacing the directories he uses with your own. I set the bosh-deployment, cf-deployment, and vbox directories inside a directory called workspace_temp.

# Deploying an App on Cloud Foundry

I haven't actually done this yet - these are just my notes that will hopefully be useful for myself or whoever else decides to do this.

To deploy our app, we need to have Robocode on our node (currently, it is in `~/workspace_temp/cloudComputing` on node5). We then need to create a manifest.yml file in the previously mentioned directory. Details can be found [here](https://docs.cloudfoundry.org/devguide/deploy-apps/manifest.html).

Once your manifest is created, navigate to the cloudComputing directory and run `cf push`. Then, if everything works out, the app will be deployed. You should then be able to access Robocode from http://cloud-computing.api.bosh-lite.com/.

However, everything clearly is not working out. Currently, I get the below error:

    ERROR Finalize failed with exception #<RuntimeError: No container can run this application. Please ensure that you've pushed a valid JVM artifact or artifacts using the -p command line argument or path manifest entry. Information about valid JVM artifacts can be found at https://github.com/cloudfoundry/java-buildpack#additional-documentation. >

Looks like we may need to specify the [Java buildpack](https://docs.cloudfoundry.org/buildpacks/). We may need to [configure this to work with Tomcat](https://github.com/cloudfoundry/java-buildpack/blob/master/docs/container-tomcat.md). Please click the links for more detail.

[This guy](https://developer.ibm.com/answers/questions/11149/can-apache-tomcat-be-deployed-using-cloud-foundry-standalone-framework-in-bluemix.html) says he was able to get a Tomcat app deployed on Cloud Foundry, so we should look into his configuration.

[This link](https://docs.cloudfoundry.org/buildpacks/java/getting-started-deploying-apps/index.html) supposedly is useful for Spring, Grails, or Ratpack, but I don't believe we are using any of those technologies.