Starting with version 1.5.0 also Organization-Administrators can use the tool to register APIs in API-Manager. This is basically supported with two different modes:  
  
**1. Unpublished APIs only**  
As long as an Organization-Administrator doesn't register/modify a "Published" API he can use the tool in the same way as an administrator.  
However, everything that needs Admin-Permissions (like Quota-Settings, Client-Apps, etc.) can be configured by the Org-Admin but is ignored, as long a no Admin-User is provided.

**2. Admin-Account configured**  
Another option for Org-Admins is to use [Environment-Specific configuration files](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Environment-property-files) which may contain an Admin-Account. With that, everything the Org-Admin-Account can do is performed internally by the Org-Admin account, for all the rest, the Admin-Account is used. That means, that APIs automatically belong to the Org-Admin Organization, Org-Admins become the owner and appear in Audit-Logs.  
The idea of this mode is to configure the Admin-Account on the CI/CD-System only to have it picked up when an OrgAdmin has initiated a CI/CD-Workflow.
