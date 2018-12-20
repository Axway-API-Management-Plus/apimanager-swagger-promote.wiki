To configure API-Outbound Authentication an "AuthenticationProfile" can be configured in the API-Contract. 

This is an example using API-Key to be send to the Downstream application:
```json
{
   "name":"My API-Name",
   "path":"/the/path/to/your/API",
   "state":"published",
   "version":"1.0.5",
   "organization":"API Development",
   "authenticationProfiles":[
      {
         "name":"_default",
         "isDefault":"true",
         "parameters":{
            "apiKey":"4249823490238490",
            "apiKeyField":"KeyId",
            "httpLocation":"QUERYSTRING_PARAMETER"
         },
         "type":"apiKey"
      }
   ]
}
```

The following type are supported: 
none (used if nothing is configured), http_basic, http_digest, apiKey, oauth, ssl

Depending on the type, the following parameters are required:  
#### HTTP-Basic / HTTP-Digest
```json
         "parameters":{
            "username":"user1",
            "password":"password1"
         },
         "type":"http_basic"
```

#### API-Key
```json
         "parameters":{
            "apiKey":"4249823490238490",
            "apiKeyField":"KeyId",
            "httpLocation":"QUERYSTRING_PARAMETER or HEADER"
         },
         "type":"apiKey"
```

#### OAuth (not yet supported)
```json
         "parameters":{
            "providerProfile":"<Name-of-configured-OAuth-Profile>",
            "ownerId":"${authentication.subject.id}"
         },
         "type":"oauth"
```

#### SSL (not yet supported)