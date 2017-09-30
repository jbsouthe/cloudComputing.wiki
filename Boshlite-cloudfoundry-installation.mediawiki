Boshlite , cf installation commands 


Boshlite , Cf installation(use as reference for installation as the cf docs aren’t up to date for bosh v2 cli)-https://banck.net/2017/03/deploying-cloud-foundry-virtualbox-using-bosh-cli-v2/


Boshlite installation , cf and app installations (command and output)
 `git clone https://github.com/cloudfoundry/bosh-deployment ~/workspace/bosh-deployment`

 `cd ~/deployments/vbox`

 `bosh create-env ~/workspace/bosh-deployment/bosh.yml \`
 `--state ./state.json \`
 `-o ~/workspace/bosh-deployment/virtualbox/cpi.yml \`
 `-o ~/workspace/bosh-deployment/virtualbox/outbound-network.yml \`
 `-o ~/workspace/bosh-deployment/bosh-lite.yml \`
 `-o ~/workspace/bosh-deployment/bosh-lite-runc.yml \`
 `-o ~/workspace/bosh-deployment/jumpbox-user.yml \`
 `--vars-store ./creds.yml \`
 `-v director_name="Bosh Lite Director" \`
 `-v internal_ip=192.168.50.6 \`
 `-v internal_gw=192.168.50.1 \`
 `-v internal_cidr=192.168.50.0/24 \`
 `-v outbound_network_name=NatNetwork `

 `bosh alias-env vbox -e 192.168.50.6 --ca-cert <(bosh int ./creds.yml --path /director_ssl/ca)`

---------------

Zookeeper  (Not necessary at all only did it to check if bosh is working)

 `bosh -e vbox update-cloud-config ~/workspace/bosh-deployment/warden/cloud-config.yml`

 `bosh -e vbox upload-stemcell https://bosh.io/d/stemcells/bosh-warden-boshlite-ubuntu-trusty-go_agent?v=3421.9 \`
 `> --sha1 1396d7877204e630b9e77ae680f492d26607461d`

 `bosh -e vbox -d zookeeper deploy <(wget -O- https://raw.githubusercontent.com/cppforlife/zookeeper-
 release/master/manifests/zookeeper.yml)`
 `bosh -e vbox -d zookeeper deploy <(wget -O- https://raw.githubusercontent.com/cppforlife/zookeeper-
 release/master/manifests/zookeeper.yml)`

-------------

Deployment manifest
 `git clone https://github.com/cloudfoundry/cf-release.git`

 `gem install bundler`

 `git clone https://github.com/cloudfoundry/cf-deployment ~/workspace/cf-deployment`

 `export STEMCELL_VERSION=$(bosh int ./cf-deployment.yml --path /stemcells/alias=default/version)`

 `bosh upload-stemcell https://bosh.io/d/stemcells/bosh-warden-boshlite-ubuntu-trusty-go_agent?v=$STEMCELL_VERSION`

 `bosh update-cloud-config ./bosh-lite/cloud-config.yml`

 `bosh -d cf deploy ./cf-deployment.yml -o ./operations/bosh-lite.yml --vars-store ~deployments/vbox/deployment-vars.yml -
  v system_domain=bosh-lite.com`

 `bosh -d cf deploy ./cf-deployment.yml -o ./operations/bosh-lite.yml --vars-store ~deployments/vbox/deployment-vars.yml -
  v system_domain=bosh-lite.com`

 `sudo yum install gcc ruby ruby-devel postgresql-libs sqlite-devel libxslt-devel libxml2-devel yajl-ruby`
 `sudo yum install gcc-c++mysql-devel postgresql-devel patch openssl`

-----------
App 

 `git clone https://github.com/cloudfoundry-samples/cf-sample-app-spring.git`

 `cd cf-sample-app-spring`

 `cf login -a https://api.run.pivotal.io`
   Email> example@gmail.com
   Password> 

 `cf apps`





