## Common Commands

Command | Description
:---- | :----
docker images | List all locally cached images.
docker ps | List all running containers.
docker stats | Display a watch-like panel with container KPIs.
docker info | Show general system-wide information about the local docker installation.
docker volume create --name ‹name› | Create shared volumes.
docker pull ‹image› | Download an image into the local cache.
docker inspect ‹name› | Show info about one specific (named) container.
docker top ‹name› | List processes *within* a running container.
docker exec -it ‹name› /bin/bash | Open a shell.