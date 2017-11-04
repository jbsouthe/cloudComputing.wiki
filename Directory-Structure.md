# ~/install+deploy_bosh+cf.sh

run this script to install and deploy a new instance of bosh and cloud foundry in case everything goes to crap

# ~/workspace

## bosh_deployment and cf_deployment

directories containing a collection of bosh and cf manifests used for deployment

## cf-helloworld

The helloworld application. To deploy, go to this directory and run `cf push`. Then navigate to `http://cf-helloworld.bosh-lite.com/`

## apache-tomcat

The sample apache tincat application. To deploy, go to `apache-tomcat/webapps/ROOT` and run `cf push`. Then navigate to `http://mytomcat.bosh-lite.com/servlets/servlet/example`

## cloudComputing

The Roboweb application. To deploy, go to `cloudComputing/apache-tomcat-7.0.81/webapps/roboweb` and run `cf push`. Then navigate to `http://cloud-computing.bosh-lite.com/`

# ~/deployments/vbox

contains stuff needed to run virtual box