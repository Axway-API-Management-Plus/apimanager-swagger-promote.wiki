The API-Contract, together with the provided Swagger-File creates the complete API-Definition needed by the API-Manager registry. 
The API-Contract basically contains everything the the Swagger-Definition isn't designed for, like the Custom-Properties to use, or which Routing-Policy should be used by the API-Manager at runtime. 

The API-Contract is a JSON-Formatted file which can contains only the needed settings for the API-Manager. This is the most minimal supported version:
```json
{
    "name": "Minimal API",
    "path": "/minimal/api/v1",
    "state": "unpublished",
    "version": "1.0.0",
    "organization": "API Development"
}
```
It will create a Backend-API + Frontend-API using default Passthrough-Security.

This can be extended about additional API-Configuration settings as explained on this page:

### Inbound Security settings
Inbound Security controls how a consuming application must authenticate themselves against the exposed API. The API-Manager support by default: API-Key, OAuth, OAuth (External), AWS-Signing, HTTP-Basic, Passthrough, Custom-Policy

_Please note:_ As of now only the Default Security-Device is supported. That means, you cannot combine multiple Security-Devices and assign it to an API.
```json
{
   "name":"API-Key secured API",
   "path":"/api/v1/apikeysecured",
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
                  "apiKeyFieldName":"${apiKeyFieldName}",
                  "takeFrom":"${takeFrom}",
                  "removeCredentialsOnSuccess":"${removeCredentialsOnSuccess}"
               }
            }
         ]
      }
   ]
}
```
