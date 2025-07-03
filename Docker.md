## Persistence

The data files created by Castle Mock can be accessed and stored outside the Docker container. In order to achieve this, you need to create a new volume. This is done by using the -v flag. Run the following command to store Castle Mock's data files in the directory your currently at.
```
docker run -d -p 8080:8080 -v $(pwd):/root/.castlemock castlemock/castlemock
```

## Older versions
Each Castle Mock version since 1.20 is marked with a tag. This means that you can download a particular version by provided a version number. A complete list of tags can be found on the following webpage: https://hub.docker.com/r/castlemock/castlemock/tags/

Run the following command to download a particular version of Castle Mock:
```
docker run -d -p 8080:8080 castlemock/castlemock:1.28
```