# How to use this Wiki

This wiki is based on Markdown, a markup language that makes your text pretty. If you have not used Markdown before, please refer to a [cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

Please try to make your documentation readable and re-usable. Don't dump long lists of terminal commands without explaining what they do and/or where you found them. Don't underestimate the value of writing high-quality documentation - you will forget what you did in a few days, but your documentation will remain here forever.

If you are trying to read a wiki page and are confused, send a message to the author.

When you add a new file or directory, I'd love if you could add it to our [directory structure wiki page](https://github.com/jbsouthe/cloudComputing/wiki/Directory-Structure) with a brief description of what it does. This will allow us to better understand the project's structure.


# Overview of the Wiki

[This](https://github.com/jbsouthe/cloudComputing/wiki/Directory-Structure) explains the current directory structure on node5

[This](https://github.com/jbsouthe/cloudComputing/wiki/Lab-Environment) has information on our lab environment's network structure

[This](https://github.com/jbsouthe/cloudComputing/wiki/Setting-up-the-Development-Environment) has information on setting up the Tomcat and MySQL instances needed to get Roboweb running.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Setting-up-Bosh-and-Cloud-Foundry) explains how to deploy Bosh and Cloud Foundry.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Deploying-an-App-on-Cloud-Foundry) explains how to set up a Hello World or Roboweb app on Cloud Foundry.

[This](https://github.com/jbsouthe/cloudComputing/wiki/CF-WebUI) explains how to deploy the Cloud Foundry Web UI.

[This](https://github.com/jbsouthe/cloudComputing/wiki/User-and-Resource-Access-Model) describes a sample access control model.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Robocode) doc discusses changes made to Robocode

[This](https://github.com/jbsouthe/cloudComputing/wiki/UAA) describes UAA.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Suspend-and-Resume-the-Bosh-director) discusses suspending and resuming the BOSH director virtual machine (always make sure to suspend before powering off the machine)


# Miscellaneous 

## Debugging

    cf logs <appname>
    cf ssh <appname>

## Modifying the build

`build.xml` contains build info. 

Run `ant` in the cloudComputing directory to re-build the app.

# Next Steps
User Authentication Layer - you should be able to login to Robocode app with a UAA account you create. You should be able to create roles and assign those roles to users. Those roles will include permissions to View, Edit, Compile, and Play with different robots in the datbase.
* Building UAA environment - Romi
* UAA integration in Robocode - John
* Robocode visibility for robots based on user authentication (SQL, JSP) - Tom, Avisha
* functionality to Add, Edit, and List roles and users, and assign those roles to users - Karan

Multitenancy - you should be able to access our Robocode instance from users in multiple organizations    

Thursday goal (11/9): UAA up and running and Robocode integrated to use UAA for authentication (for login)