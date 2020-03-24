The ultimate goal of Swagger-Promote is to simplify the API-Developer (Service-Provider) user experience and enable larger teams to manage APIs in an automated self-service fashion. This requires, that API-Developers can manage APIs on their own, without the requirement to interact with a centralized team to manage Jenkins or the API-Management platform.  

To achieve this goal, it's strongly recommended to integrate Swagger-Promote in a CI/CD pipeline for instance using Jenkins. The following document describes the best practice approach using Jenkins to integrate with Bitbucket or GitHub.  

![Jenkins Pipeline overview](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/blob/develop/misc/images/jenkins-workflow.png)

## Requirements 
#### API-Developer Teams
Developers might work in different teams and not everybody should see everything. This is managed by Access-Groups in Bitbucket or GitHub, that can be used to control access permissions for each repository.
#### No Jenkins-Admin
Using the described approach of "Organization folders" no centralized Jenkins Admin-Team is required to create Jobs/Workflows in Jenkins. Once an initial setup has been done by a Jenkins-Administrator, API-Developers can control Jenkins-Job on their own.

## Jenkinsfiles
To allow API-Developers to control Jenkins-Pipelines/Workflows on their own, they have to provide a [Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/) that is used by Jenkins to automatically create a job or pipeline in Jenkins instead of using the UI.  

Now, the remaining question is, how to tell Jenkins from where to read the Jenkins files automatically, as we don't want to configure each API-Project individually? The answer are so called Organization-Folders.

## Organization-Folders
With organization folder you can auto-discover new projects including the belonging Jenkinsfile that creates the Job or Pipeline.  
There are Jenkins-Plugins available for [GitHub](https://plugins.jenkins.io/github-branch-source/) and [Bitbucket](https://plugins.jenkins.io/cloudbees-bitbucket-branch-source/).  
Once the plugins have been installed, you can configure where to scan for new projects and automatically create the jobs/pipelines as defined in each Jenkinsfile:  
  
![Jenkins Pipeline overview](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/blob/develop/misc/images/bitbucket-organization-folder.png)  

For instance, when having the following Repositories in Bitbucket, they will be reflected in Jenkins like so fully automatically and each API-Project has it's own Pipeline/Job:  
![Bitbucket and Jenkins Pipeline overview](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/blob/develop/misc/images/bitbucket-with-jenkins.png)  

The following screenshot shows an overview about three individual projects, that may contain just the API-Definition Swagger-Promote requires or additional source-code for the application/service itself. Of course, each repository must contain the Jenkinsfile.  
![Bitbucket and Jenkins Pipeline overview](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/blob/develop/misc/images/sample-repositories.png)  

## Jenkinsfile
A very basic Jenkinsfile (this section is wip): 
```
pipeline {
    agent any
    stages {
        stage('Deploy to Dev API manager') { // for display purposes
            when {
                branch 'master' 
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'Prod_Api_Manager', passwordVariable: 'apimpwd', usernameVariable: 'apimlogin')]) {
                    sh "/home/axway/swagger-promote-1.6.5/scripts/api-import.sh -c ${env.WORKSPACE}/minimal-config.json -u ${apimlogin} -p ${apimpwd} -s api-env"
                }
            }
        }
        
        stage('Deploy to Prod API manager') { // for display purposes
            when {
                branch 'test' 
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'Dev_Api_Manager', passwordVariable: 'apimpwd', usernameVariable: 'apimlogin')]) {
                    sh "/home/axway/swagger-promote-1.6.5/scripts/scripts/api-import.sh -c ${env.WORKSPACE}/minimal-config.json -u ${apimlogin} -p ${apimpwd} -s prod"
                }
            }
        }
    }
}
```