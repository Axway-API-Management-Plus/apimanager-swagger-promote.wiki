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

The core concept is to control the API configuration, such as security, the image to be used, etc. inside API-Manager with the given API-Contract. Learn more about this [here](https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote/wiki/Control-API-Contract).