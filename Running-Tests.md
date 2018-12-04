To create an reliable and sustainable project I'm using complete end to end integration-tests right from beginning. With that End-2-End-Tests we simulate exactly the API-Developer UX, by importing a Swagger+Contract into API-Manager, validating the exposed API, do some small changes, re-importing it again and validate the exposed API has been updated.

For testing I'm using the Citrus-Framework and tests are executed after each build on Travis CI, where an API-Manager container is started, handling all Imports, Updates, etc. These tests are currently performed by an API-Manager 7.6.2 SP1.

To verify compatibility with your API-Manager version, you can run all the integration tests locally. Just do the following very simple steps:
- install Maven and Git on your machine
- start an API-Manager instance (on a Container, VM, Remote, ...)
- clone this project using git clone https://github.com/Axway-API-Management-Plus/apimanager-swagger-promote.git
- in the cloned project configure open the file: citrus-global-variables.properties
  - adjusted the hostname of the API-Manager
  - if needed adjust username + password
- open a command line/shell
- run the test with "`mvn clean verify`"

Some of the tests part of the suite expect some policies to be configured. These tests will fail, if the following policies are not configured: 
- Request policies: "Request policy 1"
- Response policies: "Response policy 1"
- Routing policies: "Routing policy 1", "Secure Headers"
- Fault Handler policies: "Default Fault Handler", "Faulthandler policy 1"
- Token information policies: "Tokeninfo policy 1"
- Inbound security policies: "Inbound security policy 1"

And to validate Custom-Properties are working please configure the following custom-properties for your API-Manager:
- customProperty1: As an Input-Field
- customProperty2: As a select option (values 1, 2, 3)
- customProperty3: As a toggle (values: true & false)

_Please note: Custom-Properties are only supported by API-Manager 7.6.2 and higher, but as long as non configured in the API-Contract the program should work with version 7.5.3 as well._