Of course the API-Swagger-Definition is key for the state of the API and changes to it must be handled like any other API-Property defined "manually" in the API-Configuration.

That means, when the __desired__ API-Swagger definition is changed, it must be recognized as a change and replicated into the API-Manager. The program is doing exactly this for you.

### How Swagger-Definition changes are detected?

The Swagger-File definition itself isn't parsed field by field to identify changes, instead the program is using internally a Byte-Comparison. In other words: Even a small change, like a an additional whitespace, or the line-ending-format (DOS vs. UNIX) is recognized as a change between the __actual__ and the __desired__ state and will lead to the needed actions to get the new Swagger-File into API-Manager.

However, as the program is designed to be part of a CI/CD-Pipeline working based on a Version-Control-System it's unlikely that unwanted changes are made to the Swagger-Definition.