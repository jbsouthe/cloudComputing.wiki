# How to use this Wiki

This wiki is based on Markdown, a markup language that makes your text pretty. If you have not used Markdown before, *please* refer to a [cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) while editing pages. Ugly pages are unhelpful pages.

Please try to make your documentation readable and re-usable. Don't just dump long lists of terminal commands without explaining what they do and/or where you found them. Don't underestimate the value of writing high-quality documentation - you and everyone else will forget what you did in a few days, but your documentation will remain here forever.

If you are trying to read a wiki page and have no clue WTF it's saying, send a Whatsapp message to the author.

Whenever you add a new file or directory, we'd love if you could add it to our [directory structure wiki page](https://github.com/jbsouthe/cloudComputing/wiki/Directory-Structure) with a brief description of what it does so we don't have a bunch of mysterious files floating around the file system :)


# Overview of the Wiki

[This](https://github.com/jbsouthe/cloudComputing/wiki/Directory-Structure) explains the current directory structure on node5

[This](https://github.com/jbsouthe/cloudComputing/wiki/Lab-Environment) has information on our lab environment's network structure

[This](https://github.com/jbsouthe/cloudComputing/wiki/Setting-up-the-Development-Environment) has information on setting up the Tomcat and MySQL instances needed to get Roboweb running.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Setting-up-Bosh-and-Cloud-Foundry) explains how to deploy Bosh and Cloud Foundry.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Deploying-an-App-on-Cloud-Foundry) explains how to set up a Hello World or Roboweb app on Cloud Foundry.

[This](https://github.com/jbsouthe/cloudComputing/wiki/CF-WebUI) explains how to deploy the Cloud Foundry Web UI.

[This](https://github.com/jbsouthe/cloudComputing/wiki/User-and-Resource-Access-Model) describes a sample access control model.

[This](https://github.com/jbsouthe/cloudComputing/wiki/Robocode) doc discusses changes made to Robocode


# Miscellaneous 

## Debugging

    cf logs <appname>
    cf ssh <appname>

## Modifying the build

`build.xml` contains build info. 

Run `ant` in the cloudComputing directory to re-build the app.

# Next Steps
User Authentication Layer - you should be able to login to Robocode app with a UAA account you create
    Building UAA environment - Romi
    UAA integration - John
    Robocode visibility for robots based on user authentication (SQL, JSP) - Tom, Avisha
    functionality to Add, Edit, List, etc. users - ???

Multitenancy - you should be able to access our Robocode instance from users in multiple organizations    

Thursday goal (11/9): UAA up and running and Robocode integrated to use UAA for authentication (for login)