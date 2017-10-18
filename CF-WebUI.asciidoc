    CF WebUI is web front-end for Cloud Foundry. 

    You can get an overview of this GUI on https://icclab.github.io/cf-webui/ web page.

    Below are the steps to deploy CF WebUI as an app on Cloud Foundry:
    1. Clone the project -
       `$ git clone https://github.com/icclab/cf-webui.git`

    2. Change directory to cf-webui -
       `$ cd cf-webui`
       
       Update the manifest.yml, present inside cf-webui folder, to contain correct API endpoint (https://api.bosh-    lite.com).

    3. Install npm packages: 
       `$ npm install`
       
       Use below command to install npm -
       `$ sudo yum install npm`

    4. Build the application using Grunt: 
       `$ grunt build`
    
       Use below command to install grunt -
       `$ sudo npm install -g grunt-cli`

    6. Push this application to Cloud Foundry using the cf Command Line Interface (CLI): 
       `$ cf push cf-webui`

    7. Create user using cf CLI -
       `$ cf create-user uaadmin uaadmin`

       Assign role to the user using below command -
       `$ cf set-org-role uaadmin cloudfoundry OrgManager`

    8. Login into CF WebUI using https://cf-webui.bosh-lite.com/ URL and below credentials:
       User - uaadmin
       Password - uaadmin

      `$ cf apps`
      Getting apps in org cloudfoundry / space development as admin...
      OK

      name              requested state   instances   memory   disk   urls
      cf-webui          started           1/1         128M     1G     cf-webui.bosh-lite.com, console-cf-webui-antienzymatic-chronicle.bosh-lite.com



