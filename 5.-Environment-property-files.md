Until version 1.5.0 it was required to provide all parameters as Command-Line parameters like this:  
```
run-swagger-import.bat -a samples/petstore.json -c samples/minimal-config.json -h localhost -u apiadmin -p changeme -clientAppsMode ignore -ignoreQuotas true
```
Starting from version 1.5.0 it is possible to declare general information, like username, password, host, ignoreQuotaSettings, etc. in a properties file located in the new `conf` folder. These property-files can take in all parameters that are used & known before as command-line options. Of course, Command-Line-Options are still supported.  

Also the Environment-Properties do support the staging concept as explained below. Take the following example:  
```
run-swagger-import.bat -c samples/minimal-config-api-definition.json -s prod
``` 
With this instruction, the API-Configuration & API-Definition is loaded from the config-file and the tool will lookup required parameters based on the stage (or environment) **prod** in the following sequence:  
1. conf/env.properties --> Most generic parameters for all stages  
2. conf/env.prod.properties --> Specific parameters for the production environment (may override generic ones)  
3. Command-Line parameters --> Given command line parameters override environment files  

Future plan, is maybe to use these property files even for enforcement of certain things, like the right security or tags on a given stage. Or use it to auto-inject some default stuff which are valid for all APIs on a stage.

### An example environment file:
```
#
# Use this file to control common settings for all stages.
# 

# This user is the primary user 
# might be an Admin or OrgAdmin
# username=orgAdminUserABC
# password=orgAdminPassword

# Admin-Credentials to use, when tool is started without 
# an admin account. If an admin-account is provided this is ignored.
admin_username=apiadmin
admin_password=changeme

# Hostname the API-Manager is listening
host=api-manager.customer.com

# Port the API-Manager is listening. Defaults to 8075
port=8175

# Control is breaking changes should be applied. Defaults to false
force=true

# Should defined quotas being used or not. Defaults to false
ignoreQuotas=true

# Controls how configured Client-Applications are treated. Defaults to replace!
# clientAppsMode=replace
clientAppsMode=ignore
# clientAppsMode=add

# Controls how configured Client-Organizations are treated. Defaults to replace!
# clientOrgsMode=replace
# clientOrgsMode=ignore
clientOrgsMode=add

# If set, the tool wont load the env.properties. Defaults to false.
# ignoreAdminAccount=true
```