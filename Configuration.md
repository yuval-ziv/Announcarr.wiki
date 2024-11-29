# Controlling the configuration
There are two ways to control the configuration of Announcarr.

## .env file
Edit the .env file that you supply to the docker container.

## appsettings.json file
This is the less intuitive way. You edit the appsettings.json file, either in the publish output (if you built it yourself), or by creating a volume and overriding the file in the container.

### Override appsettings.json
#### Docker Compose
Add this compose section to your compose file
```docker
...
    volumes:
      ...
      - /path/to/custom/appsettings.json:/app/appsettings.json
...
```
#### Docker Run
Add this to your docker run command:
```bash
docker run ... -v /path/to/custom/appsettings.json:/app/appsettings.json ... ghcr.io/yuval-ziv/announcarr:master
```


