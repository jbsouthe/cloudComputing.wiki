Literally just follow [this guide](https://banck.net/2017/03/deploying-cloud-foundry-virtualbox-using-bosh-cli-v2/), replacing the directories he uses with your own. I set the bosh-deployment, cf-deployment, and vbox directories inside a directory called `~/workspace`.

Here is our Bosh Lite Director Information:

    Name      Bosh Lite Director                    
    UUID      1e807475-9f24-4e35-9f46-6637e9083b88  
    Version   263.4.0 (00000000)                    
    CPI       warden_cpi                            
    Features  compiled_package_cache: disabled      
              config_server: disabled               
              dns: disabled                         
              snapshots: disabled                   
    User      (not logged in)

To deploy a Bosh director:

    bosh create-env bosh-deployment/bosh.yml --state ~/deployments/vbox/state.json -o bosh-deployment/virtualbox/cpi.yml  -o bosh-deployment/virtualbox/outbound-network.yml -o bosh-deployment/bosh-lite.yml -o bosh-deployment/bosh-lite-runc.yml -o bosh-deployment/jumpbox-user.yml --vars-store deployments/vbox/creds.yml  -v director_name="Bosh Lite Director" -v internal_ip=192.168.50.6   -v internal_gw=192.168.50.1   -v internal_cidr=192.168.50.0/24 -v outbound_network_name=NatNetwork