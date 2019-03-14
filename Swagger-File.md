Of course the API-Swagger-Definition is key for the state of the API and changes to it must be handled like any other API-Property defined "manually" in the API-Configuration.

That means, when the __desired__ API-Swagger definition is changed, it must be recognized as a change and replicated into the API-Manager. The program is doing exactly this for you.

### How Swagger-Definition changes are detected?

The Swagger-File definition itself isn't parsed field by field to identify changes, instead the program is using internally a Byte-Comparison. In other words: Even a small change, like a an additional whitespace, or the line-ending-format (DOS vs. UNIX) is recognized as a change between the __actual__ and the __desired__ state and will lead to the needed actions to get the new Swagger-File into API-Manager.

However, as the program is designed to be part of a CI/CD-Pipeline working based on a Version-Control-System it's unlikely that unwanted changes are made to the Swagger-Definition.

### Options to provide the Swagger-File
You have three options to provide the Swagger-File to the tool:  
**1. Local filesystem**  
Provide a relative or absolute path to the Swagger-File   
Examples:  
`-s sample/petstore.json`  
`-s /home/git/any/path/myswagger.json`  

**2. Remote URL reference by file**  
In cases you want reference a Remote-Swagger file, but still requiring to version-control this information, create a file such as:  
`any-name-of-my-swagger.url`  
In the first line of the file provide the URL to the JSON-Based Swagger-File. This may include username/password for a HTTP-Basic authentication:  
`[myuser/mypasswd@]https://any.host.com/path/to/swagger.json`  
It is important to know, that the tool running on a CI/CD-Slave must have access to that endpoint in order to download the Swagger-Definition. It is NOT the API-Manager downloading the Swagger-File. Proxy-Support is not yet supported.

**3. Remote URL interactively provided**  
In cases where you want to execute the tool interactively and just simply using a URL, you can provide it in the same format to the -s parameter.  
Example:  
`-s [myuser/mypasswd@]https://any.host.com/path/to/swagger.json`  