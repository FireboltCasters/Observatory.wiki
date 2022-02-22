# Docker

If your docker-compose.yaml file is not in the root folder of your observing git repository you have to configure it. To give Observatory the proper location of you docker-compose.yaml file you can add in the ```.env``` file and corresponding in the Observatory ```docker-compoye.yaml``` file:

```
FOLDER_PATH_TO_DOCKER_PROJECT="/root/Services/GitRepo/DockerFolder/"
```