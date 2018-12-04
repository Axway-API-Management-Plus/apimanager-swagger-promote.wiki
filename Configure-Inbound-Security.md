This is a dedicated page for the [API-Contract](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Control-API-Contract) to explain how to configure the different API Inbound-Security options. Most of the fields are self-explanatory, hence only relevant fields are explain underneath the example:

### API-Key security
```json
{
   "name":"API-Key secured API",
   "path":"/api/v1/apikey",
   "state":"unpublished",
   "version":"1.0.0",
   "organization":"API Development",
   "securityProfiles":[
      {
         "name":"_default",
         "isDefault":true,
         "devices":[
            {
               "name":"API Key",
               "type":"apiKey",
               "order":0,
               "properties":{
                  "apiKeyFieldName":"KeyId",
                  "takeFrom":"HEADER",
                  "removeCredentialsOnSuccess":"true"
               }
            }
         ]
      }
   ]
}
```
Explained fields:  
**"name":"_default"** - Don't change this. Will be used to identify this profile, as the main API-Security profile  
**"isDefault":true** - Don't change this. Basically the same as before  
**"devices"** - As of today, only one security device is supported. Don't add additional devices  
**"order":0** - Don't change this.  
**"takeFrom"** - Can be HEADER or QUERY  

From here: TODO