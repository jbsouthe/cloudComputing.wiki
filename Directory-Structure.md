# RobocodeV1

This is the version of Robocode we are developing on. Not Robocode-old.

# ~/workspace/cloudComputing/install+deploy_bosh+cf.sh

run this script to install and deploy a new instance of bosh and cloud foundry in case everything goes to crap

# ~/workspace

## bosh_deployment and cf_deployment

directories containing a collection of bosh and cf manifests used for deployment

## cf-helloworld

The helloworld application. To deploy, go to this directory and run `cf push`. Then navigate to `http://cf-helloworld.bosh-lite.com/`

## apache-tomcat

The sample apache tincat application. To deploy, go to `apache-tomcat/webapps/ROOT` and run `cf push`. Then navigate to `http://mytomcat.bosh-lite.com/servlets/servlet/example`

## cloudComputing

The Roboweb application. To deploy, go to `cloudComputing/dist/local/robodev` and run `cf push`. Then navigate to `http://robodev.bosh-lite.com/`

# ~/deployments/vbox

contains stuff needed to run virtual box

# /etc/httpd/conf/httpd.conf

config for Apache web server; load balancer; serves as forwarder for deployment