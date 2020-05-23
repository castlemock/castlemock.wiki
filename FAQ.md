## How do I load projects file directly after the Docker container is initiated?
There are two ways to achieve this:

1. **Docker volume:** Create a Docker volume and store the Castle Mock files outside the Docker container. More information and example can be found on the following wiki page: https://github.com/castlemock/castlemock/wiki/Docker#persistence 
2. **REST API:** Use Castle Mock's REST API to import projects once the Docker container is initiated. The REST API documentation can be found within Castle Mock by going to the following address: http://{CONTAINER IP}:8080/castlemock/doc/api/rest. The 'Import project' service can be found under the 'Core' and takes the project type (soap/rest) and the file that you wish to import. You also need to provide a basic authorization header for authorization. The basic authorization header value is the username and password combined with a colon (:) with a Base64 encoding (More information about basic authorization can be found here: https://en.wikipedia.org/wiki/Basic_access_authentication).

### Example
The following example uploads a SOAP project with the username 'admin' and password 'admin': 

    curl -X POST "http://{CONTAINER IP}:8080/castlemock/api/rest/core/project/soap/import" 
    -H "accept: /" 
    -H "Authorization: Basic YWRtaW46YWRtaW4=" 
    -H "Content-Type: multipart/form-data" 
    -F "file=@project-soap-QrTaXl.xml;type=text/xml"