Starting from version 1.3 of the tool, it is possible to control as part of the API-Configuration which organizations will have access to the API. This is very handy, when creating a new API and automatically make it available to a desired set or even ALL organizations without the need to step into the API-Manager. 
In combination with the Application-Subscription [(Learn more)](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Manage-Application-Subscriptions) management capability, an API-Developer can configure and immediately test his API, without ever touching the API-Manager UI or REST-API. 

To configure organizations extend the API-Configuration as following:
```json
{
    "name": "Minimal API",
    "path": "/minimal/api/v1",
    "state": "unpublished",
    "version": "1.0.0",
    "organization": "API Development", 
    "clientOrganizations":[
      "Another org", 
      "My Partner",
      "......",
   ]
}
```
If you want to grant access to your API to all organizations, configure it like this:
```json
{
    "name": "Minimal API",
    "path": "/minimal/api/v1",
    "state": "unpublished",
    "version": "1.0.0",
    "organization": "API Development", 
    "clientOrganizations":[
      "ALL"
   ]
}
```
Please note the following: 
- if you change it back from ALL to maybe 2 Orgs only, the tool will revoke access to all other organizations (this includes existing application-subscriptions) 
- if new organizations has been added to the API-Manager, since the last API deployment, the tool will realize this delta and grant access to the newly added organizations  

In some situations, e.g. deployment to production-environment, it might be desired to ignore configured Client-Organizations. You can do that, with the optional parameter: -io true (see usage for more information)
