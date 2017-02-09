- docker build (Build an image from a Dockerfile): 

code:

docker build [OPTIONS] PATH | URL | -

- docker commit (Create a new image from a container’s changes) :

code : 

docker commit [OPTIONS] CONTAINER [REPOSITORY[:TAG]] 

- docker create (Create a new container) :  

code:

docker create [OPTIONS] IMAGE [COMMAND] [ARG...]

- docker image : (Manage images)

code : 

docker image COMMAND 

docker images 

- docker inspect (Return low-level information on Docker objects)

code : 

docker inspect [OPTIONS] NAME|ID [NAME|ID...]

- docker kill (Kill one or more running containers)

code: 

docker kill [OPTIONS] CONTAINER [CONTAINER...]

- docker network (Manage networks) : 

code : 

docker network COMMAND

- docker port (List port mappings or a specific mapping for the container) 

code : 

docker port CONTAINER [PRIVATE_PORT[/PROTO]]

- Pour copier un fichier d'un conteneur vers l'hôte, vous pouvez utiliser la commande :

 docker cp <containerId>:/file/path/within/container /host/path/target

- docker pull (Pull an image or a repository from a registry)

code: 

docker pull [OPTIONS] NAME[:TAG|@DIGEST]

- docker push (Push an image or a repository to a registry)

code:

docker push [OPTIONS] NAME[:TAG]

- docker restart (Restart one or more containers)

code: 

docker restart [OPTIONS] CONTAINER [CONTAINER...]

- docker rm (Remove one or more containers)

code:

docker rm [OPTIONS] CONTAINER [CONTAINER...]

- docker rmi (Remove one or more images)

code: 

docker rmi [OPTIONS] IMAGE [IMAGE...]

- docker search (Search the Docker Hub for images)

code: 

docker search [OPTIONS] TERM

- docker volume (Manage volumes)

code:

docker volume COMMAND COMMAND

* command exemples : 

a) La récupération :

Docker propose également d’héberger et partager des containers ce qui permet de pouvoir facilement les rechercher et les utiliser.

Recherche en ligne de commande:

![](https://github.com/walid-amer/docker-container/blob/master/1.jpg)

ou en ligne sur https://index.docker.io  .

Récupération pour utilisation

 ![](https://github.com/walid-amer/docker-container/blob/master/2.jpg)

Vérification que l’image est bien disponible.

![](https://github.com/walid-amer/docker-container/blob/master/3.jpg)

L’exécution

docker run -p :8080 bbytes/tomcat7 -rm

![](https://github.com/walid-amer/docker-container/blob/master/4.jpg)