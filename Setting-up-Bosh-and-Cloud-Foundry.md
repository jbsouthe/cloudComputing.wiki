Delete the Bosh Director VM if you already have it

Run the `./install+deploy_bosh+cf.sh` script in the cloudComputing directory

---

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

Our Bosh Director's API endpoint is `192.168.50.6`.

To get the password for the Bosh Director:

    cd ~/workspace/deployments/vbox
    bosh int creds.yml --path /admin_password