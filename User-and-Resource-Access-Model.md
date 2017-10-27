In Cloud Foundry, there are 3 organization roles - OrgManager, BillingManager, and OrgAuditor - and 3 space roles - SpaceManager, SpaceDeveloper, and SpaceAuditor.

See [this](https://docs.cloudfoundry.org/adminguide/cli-user-management.html) for more info about Cloud Foundry's role system.

# Orgs

* Google
    * Spaces:
        * Robocode-Prod
        * Robocode-Dev  (shared w/ Facebook)
* Facebook
    * Spaces:
        * Robocode-Dev  (shared w/ Google)
        * Hello World


# Permissions

There are 2 applications running on Cloud Foundry - HelloWorld and Robocode.

## HelloWorld

HelloWorld has only one resource, the program itself. It only has 1 permission:

1. EXECUTE  (you can view the HelloWorld application)

## RoboCode

Robocode has many resources. These resources are Robots stored in our MySQL/Redis database. Robots have 4 different permissions:

1. READ     (you can read the Robot's source code in Robocode)
2. WRITE    (you can edit the Robot's source code in Robocode)
3. COMPILE  (you can compile the Robot's source code in Robocode)
4. PLAY     (you can use the Robot to battle in Robocode)

For now, we will assume there are only two Robots - Fire and Corner. Each user has a unique set of access permissions for each Robot. For example, Karan is able to read and play with all the Robots, but does not have write access to Corner.


# Users

* Romi is the Admin - she has all permissions in all orgs and spaces
* Tom is an Org Auditor for Google - he has READ and PLAY access to all Robots in both Robocode-Prod and Robocode-Dev, but cannot WRITE or COMPILE
* John is a Space Manager for Robocode-Prod and Robocode-Dev - he has READ, WRITE, COMPILE, and PLAY access to all Robots in both spaces.
* Karan is a Space Developer for Robocode-Dev who works on Fire - he has READ, WRITE, COMPILE, and PLAY access to Fire, but only READ and PLAY access to Corner. He is also an Space Auditor for Robocode-Prod, granting him PLAY access to all Robots.
* Avisha is a Space Developer for Robocode-Dev who works on Corner - She has READ, WRITE, COMPILE, and PLAY access to Corner, but only READ and PLAY access to Fire. She is also an Space Auditor for Robocode-Prod, granting her PLAY access to all Robots.
* Arun is a Space Manager for HelloWorld. He has EXECUTE access to HelloWorld.