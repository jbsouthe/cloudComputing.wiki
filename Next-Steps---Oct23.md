Professor's written requirements as of 10/26:

Hi,
From your current design, several things need to be addressed. We need more detailed design document.
1. Need to make sure external accesses using url directly is impossible. Please discuss how you can achieve this goal.
2. Need to consider how to enforce access rights after longin and instantiated a role.
3. Need to consider orgs and spaces, current diagram only has orgs.

At the same time try to work on other parts.
1. Scoring
2. UAA login integration
3. Functionalities of RoboCode (You can decide to what extend you want your RoboCode to be)

-----

/home/admin/apache-tomcat-7.0.81/webapps/roboweb/RoboCode-Applet/fwdforce_com/appweb/src/robocode

1. scoring mechanism
2. provide routing mechanism, done, but needs to be documented
3. protection of URL & Database with authentication and partitioning in DB
4. Multi-tenant Access Control, some shared access; each tenant needs role hierarchy and access control - add separate Orgs _and_ Spaces to the access control diagram
5. Add user authentication to app based on UAA (rather than our own user authentication layer)
6. Create a "design doc/diagram" visualizing the above points, as well as the routing and role hierarchy (finished)
7. Security diagram - needs to be more detailed / lower-level