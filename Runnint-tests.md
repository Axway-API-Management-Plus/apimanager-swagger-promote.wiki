To create an reliable and sustainable project we are using complete end to end integration-tests right from beginning. With that we will simulate exactly the API-Developer UX, by importing a Swagger+Contract into API-Manager, validating the exposed API, do some small changes, re-import and validate the exposed API has been updated.

For testing we are using the Citrus-Framework and tests are executed after each build on Travis CI, where an API-Manager container is started, handling all Imports, Updates, etc.

To run the integration tests locally do the following:
- start an API-Management instance (on a Container, VM, remote, ...)
- configure this API-Manager host in the Citrus-Properties: citrus-global-variables.properties
- if needed adjust username + password
- run the test with "mvn clean verify"

The following custom policies are configured:
- Request policies: "Request policy 1"
- Response policies: "Response policy 1"
- Routing policies: "Routing policy 1", "Secure Headers"
- Fault Handler policies: "Default Fault Handler", "Faulthandler policy 1"
- Token information policies: "Tokeninfo policy 1"
- Inbound security policies: "Inbound security policy 1"
