Getting started with the API-Manager Promote CLI is very simple. 

You need the following:
- an API-Manager Version 7.X up & running
  - the project has been tested with version 7.6.2 SP2 (you can verify compatibility yourself as described [here](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Running-Tests))
- an environment to execute a very simple Shell-Script, which wraps a Java-Program
- an installed Java Runtime Environment 8 or higher and JAVA_HOME configured
- the machine must have access to the API-Manager REST-API on Default-Port: 8075

Download: 
- download the latest release from [here](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/releases)
- extract the archive at any place you want

Usage:
- call the script: scripts/run-swagger-import.sh to print the usage

```
usage: Swagger-Import -a <./swagger.xyz.json> -c <./api_contract.json> [-f <true/false>] -h <api-host> -p <changeme> [-s <preprod>] -u
       <apiadmin>
 -a,--swagger <./swagger.xyz.json>     The Swagger-API Definition (JSON-Formated) in local-filesystem
 -c,--contract <./api_contract.json>   This is the JSON-Formatted API-Contract containing information how to expose the API
 -f,--force <true/false>               Force breaking changes to be imported potentially update existing APIs
 -h,--host <api-host>                  The API-Manager hostname the API should be imported
 -p,--password <changeme>              Password used to authenticate
 -s,--stage <preprod>                  The stage this API should be import. Will be used to lookup stage overrides.
 -u,--username <apiadmin>              Username used to authenticate
You may run one of the samples
scripts/run-swagger-import.sh -a samples/petstore.json -c samples/minimal-config.json -h localhost -u apiadmin -p changeme
```json

The core concept is to control the API configuration, such as security, the image to be used, etc. inside API-Manager with the given API-Contract. Learn more about this [here](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Control-API-Contract).

With that, you are good to go, reading details about the [API-Contract](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Control-API-Contract).