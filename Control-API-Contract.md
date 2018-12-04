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

### API-General basic settings
**name** - Just the name of the API. Can be changed at any time  
**path** - This is key, as it's used to identify the existing __actual__ API in API-Manager. When changed a new API is created  
**state** - Defines the state of the API. Supported: unpublished, published, deprecated, retired & deleted  
**summary** - The API-Summary line  
**image** - Provide the name of the image. The file must stored in the same directory as the Swagger and Contract  
**version** - Is no key information. Can be changed and will be set even to an existing API found based on the path  
**organization** - The organization this API should belong to  
**descriptionType** - What kind of description to be used: original, manual, url or markdown  
**descriptionManual** - When type: manual, the provided API Markdown description  
**descriptionUrl** - When type: url, points to the URL containing the API-Description  
**descriptionMarkdown** - When type: markdown, must start with a ${env.PROPERTY} resolving to a location on HDD  
**vhost** - The V-Host this API should be exposed when Published  

Please see the sample: samples/complete-config.json for further reference.

### Tags
The tags are provided at the root level of the API-Definition. 
```json
"tags":{
   "tag-name 2":[
      "value 3",
      "value 4"
   ],
   "tag-name 1":[
      "value 1",
      "value 2"
   ]
}
```

### Custom-Properties
The Custom-Properties are provided at the root level of the API-Definition. The program validates, that the provided custom properties are configured and valid the API-Manager.
```json
"customProperties":{
   "customProperty1":"Test-Input 1",
   "customProperty2":"1",
   "customProperty3":"true"
}
```

### Inbound Security settings
Inbound Security controls how a consuming application must authenticate themselves against the exposed API. The API-Manager support by default: API-Key, OAuth, OAuth (External), AWS-Signing, HTTP-Basic, Passthrough, Custom-Policy

_Please note:_ As of now only the Default Security-Device is supported. That means, you cannot combine multiple security devices and link it to the API.

Learn more about Inbound Security config [here](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Configure-Inbound-Security)

### API Outbound Settings
The settings provided in the Outbound-Profiles reflects what can be done in the API-Manager FE-API Tab: Outbound. This includes which polices to use or what kind of authentication to be used for the downstream server.

```json
"outboundProfiles":{
   "_default":{
      "requestPolicy":"Request policy 1",
      "routePolicy":"Routing policy 1",
      "responsePolicy":"Response policy 1",
      "faultHandlerPolicy":"Faulthandler policy 1"
   }
}
```
The program validates, that the Policies configured here are configured in API-Manager, if not an error is returned.

### CORS-Profile Settings
_Please note:_ Potentially not fully supported yet.
```json
"corsProfiles":[
   {
      "name":"_default",
      "isDefault":true,
      "origins":[
         "*"
      ],
      "allowedHeaders":[

      ],
      "exposedHeaders":[
         "X-CorrelationID"
      ],
      "supportCredentials":false,
      "maxAgeSeconds":0
   },
   {
      "name":"TEST-Cors",
      "isDefault":false,
      "origins":[
         "*"
      ],
      "allowedHeaders":[
         "Authorization"
      ],
      "exposedHeaders":[
         "via"
      ],
      "supportCredentials":false,
      "maxAgeSeconds":0
   }
]
```