# Welcome to the API-Manager Swagger-Promote wiki!

The intention of this program is to deploy a Swagger-File (V2.0) plus an API-Contract (JSON-Based) into Axway API-Manager V7. The Swagger-File can be either code-generated or designed in a Swagger-Editor (Stoplight.io or any other Swagger-Editor) when using an API-First approach.
With that it should support a straightforward Developer-UX, were an Application-Developer is changing an API-Definition and for testing/verification the API needs to be replaced in API-Manager with every change.

Besides the Swagger-API-Definition itself an API-Contract must be maintained by the Application-Developer, which contains everything the API-Manager needs, which is not in the Swagger-Definition it self. This contract should be JSON-Based.

![API-Manager Swagger-Promote overview]( https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/blob/master/src/lib/images/apimanager-swagger-promote-overview.png )

With that, the Version-Control-System of your choice, becomes the Single-Source-of-Truth.

__To be clear: This is WIP or what the plan for this project is.__

### API-Contract example
```json
{
   "apim":{
      "name":"test",
      "path":"/test",
      "version":"1.0.0",
      "url":"https://183.13.1.10:8075",
      "username":"",
      "password":"e",
      "organization":{
         "development":"API Development",
         "target":[
            "Community",
            "Axway"
         ]
      },
      "authentication":{
         "name":"API Key",
         "type":"apiKey",
         "properties":{
            "apiKeyFieldName":"KeyId",
            "takeFrom":"HEADER",
            "removeCredentialsOnSuccess":"true"
         }
      }
   },
   "api":{
      "modelName":"petstore.json",
      "authentication":{
         "name":"Basic Auth",
         "type":"basicAuth",
         "properties":{
            "username":"test",
            "password":"HEADER"
         }
      }
   }
}
```

### For that the following is needed:
__General__
* API-Manager (API-Manager Host, Port, User, Password) parameters must be externalized to be used flexible in CI/CD.
* the API-Contract must support "stages", for information different between each (PROD vs. PRE-PROD)
  * this should done using overrides (e.g. contract.prod.json vs. contract.preprod.json) only including the changed parameters.
* this staging information should be maintained in the same file, that the Developer needs to maintains only 1 file
* initially it must support API-Create & API-Update
* return with proper Return-Codes on all actions to provide feedback to the CI/CD-Tool

As the developer shouldn't care about an API must be created or updated, the Swagger-Promote program should make the decision on the following rules:
1. Try to find an existing API, with the _same_ exposure path
2. If not, "Create" a new API
3. If an API is found, compare the version number from that API with the version number in the API-Contract
4. If version-numbers are equal, update the existing API
5. If version-number is different, create a new API and leave the existing untouched

For __Create__ the following must happen:
* import the Swagger-API-Spec + API-Contract as a API-Manager Backend-API and assigning it to the given Organization
* for import use the user-information given in the API-Contract file
* create a Frontend-API and adjust the settings according to the API-Contract, this includes: 
  * API-Security, Exposure-Path, Custom-Policy-Settings, API-Name, Summary, Desc., Tags, Images, Custom-Properties

From here the API-Developer must use the API-Manager UI to assign permissions for that API to some organizations and subscribe with an application to that API. This is only needed when creating the API for the first time, as Update takes over this settings.

__Update__
* Condition here: An existing API has been found
* Import the new Swagger-API-Spec + Contract as on _Create_ including all settings
* Call "Upgrade access to new API" using the "old" API and provide access to just "imported" API
* Unpublish the old API
* Publish the new API
* Delete the old API (this could be implemented based on a parameter in the API-Contract)