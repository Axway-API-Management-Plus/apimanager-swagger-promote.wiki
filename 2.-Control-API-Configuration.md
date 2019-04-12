The API-Configuration, together with the provided Swagger- or WSDL-File creates the complete API-Definition needed by the API-Manager registry. 
The API-Configuration file basically contains everything the API-Definition (Swagger/WSDL) itself isn't made for, like Custom-Properties to use, or which Routing-Policy should be used by the API-Manager at runtime. 

The API-Config is a JSON-Formatted file which can contains only the needed settings for the API-Manager. This is the most minimal supported version:
```json
{
    "name": "Minimal API",
    "path": "/minimal/api/v1",
    "state": "unpublished",
    "version": "1.0.0",
    "apiDefinition": "samples/petstore.json",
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
**image** - Provide the name of the image. The file must be stored either in the same directory as the Swagger or relative to it.  
**version** - Is no key information. Can be changed and will be set even to an existing API found based on the path  
**apiDefinition** - As an alternative to parameter -a define the Swagger/WSDL in the configuration file
**organization** - The organization this API should belong to  
**descriptionType** - What kind of description to be used: original, manual, url or markdown  
**descriptionManual** - When type: manual, the provided API Markdown description  
**descriptionUrl** - When type: url, points to the URL containing the API-Description  
**descriptionMarkdown** - When type: markdown, must start with a ${env.PROPERTY} resolving to a location on HDD  
**vhost** - The V-Host this API should be exposed when Published  (works only on a published API)
**backendBasepath** -  Overwrite the hostname + port provided in the Swagger-File.

It is highly recommended to review the Example-Configuration files stored in samples folder for further reference.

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

### API-Outbound Authentication
This controls how the API-Manager itself should authenticate themselves to the API-Service-Provider. The following is supported today: API-Key, HTTP-Basic, HTTP Digest, Custom-Policy
Support for OAuth & SSL will be added soon.

_Please note:_ As of now only the Default Authentication-Device is supported. That means, you cannot combine multiple Authentictation devices and link it to the API.

Learn more about API-Outbound Security config [here](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Configure-API-Outbound-Authentication)

### Custom-Policies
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

### Certificates Settings
To import certificates used for Inbound- and Outbound-Communication please add the following to your API-Config at the Root-Level:
```json
"caCerts":[
   {
      "certFile":"/com/axway/apim/test/files/cacerts/swaggerio.crt",
      "useForOutbound":true,
      "useForInbound":false
   },
   {
      "certFile":"/com/axway/apim/test/files/cacerts/GoDaddyRootCertificateAuthority-G2.crt",
      "useForOutbound":true,
      "useForInbound":false
   },
   {
      "certFile":"/com/axway/apim/test/files/cacerts/GoDaddySecureCertificateAuthority-G2.crt",
      "useForOutbound":true,
      "useForInbound":false
   }
]
```
The provided certificate files will be automatically be uploaded to the API-Manager. You can use relative and absolute paths in combination. **Relative means: Relative to the given Swagger-File!!**     
**Import to note:** By default the API-Manager automatically downloads all required Certificates from the Backend-Services. As long, as you don't need any custom certificate there is no need to add one here.  
However, if you need to use at least one custom certificate, this will be considered as the "desired" state and therefore all certificates are overwritten by the one you defined. That means, you have to include all certificates, when using 1 Custom-Certificate.

### CORS-Profile Settings
_Please note:_ At the moment only a global CORS-Profile for all methods can be configured.
```json
"corsProfiles":[
   {
      "name":"New CORS Profile",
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
**isDefault** - No need to change.

### Quota setup
Please refer to [Configute API-Quotas](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Configure-API-Quotas)