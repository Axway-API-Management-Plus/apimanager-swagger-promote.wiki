Welcome to the apimanager-swagger-promote wiki!

Requirements:
The Program should be used to deploy a Swagger-File (V2.0) plus an API-Contract into API-Manager V7. It should support a straightforward Developer-UX, were an Application-Developer is changing an API-Definition quite often and needs to replace the API in API-Manager with every change. 

- For that the following is needed:
  - API-Manager parameters must be externalized (API-Manager Host, Port, User, Password)
  - the API-Contract must support "stages", for information different between each (PROD vs. PRE-PROD)
  - this staging information should be maintained in the same file
  - it must support API-Create & API-Update
    - for Update: To identify an existing API, the URI + Version number is used
  - the contract must support everything that is needed for the API-Manager
    - API-Meta-Information (Summary, Image, Tags, ...)
    - Potentially defined Custom-Properties
    - Assigned Orgs
    - API-Security
    - Exposure-Path