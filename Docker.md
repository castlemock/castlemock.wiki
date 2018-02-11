# Docker

> Docker is an open-source project that automates the deployment of applications inside software containers, by providing an additional layer of abstraction and automation of operating-system-level virtualization on Linux.


***


Castle Mock absolutely loves Docker. Docker allows you to simply setup and deploy your own instance of Castle Mock, by just typing one line. Download and install Docker by visiting their web page: https://docker.com

Use our official Docker image to setup and test Castle Mock:
```
docker run -d -p 8080:8080 castlemock/castlemock
```

Castle Mock can be accessed from the following address after the installation is finished:
```
http://{CONTAINER IP}:8080/castlemock
```

For more information and details: https://hub.docker.com/r/castlemock/castlemock

## Persistence

The data files created by Castle Mock can be accessed and stored outside the Docker container. In order to achieve this, you need to create a new volume. This is done by using the -v flag. Run the following command to store Castle Mock's data files in the directory your currently at.
```
docker run -d -p 8080:8080 -v $(pwd):/root/.castlemock castlemock/castlemock
```