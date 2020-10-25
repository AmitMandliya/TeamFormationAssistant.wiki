# Setting up the development environment

Setting up with Docker is a one click process and you do not have to worry about any installation documentation given in rest of the wiki pages.<br>
Those documents can be used if you wish to not do the installation via Docker.

### Pre-Requisites:
* [Docker](https://docs.docker.com/get-docker/)

### To build the project:
``` docker-compose up --build -d```

-d option allows for running the container in the background. If you want to debug the application, run the application without -d

### Some useful commands
* Getting into the bash of the container
``` 
 docker ps  -> this will give you the container name 
 docker exec -it <container-name> bash 
```

Here is how you can do it 
[Here](https://youtu.be/h9s_frfAIPU)
