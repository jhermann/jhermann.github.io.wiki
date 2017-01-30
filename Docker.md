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

## Container ⇔ Host Data Exchange

Exchange data in `$PWD` with a container via a volume:

    docker run --rm -it -u $(id -u):$(id -g) -v "${PWD}:/data" -w "/data" debian:8 touch testfile

Copy created stuff out of a container (builder pattern):

```sh
name="foo-$$"
docker run --name $name builder-image script/build path/to/artifact
docker cp $name:path/to/artifact artifact
docker stop $name
docker rm $name
```

Use `docker create -i …` followed by `docker cp` and `docker start -ai` to get data into the container.
See [this post](http://blog.slashdeploy.com/2016/11/07/docker-build-container-pattern/) for more.


## Tooling

* [GitLab CI Docker Integration](https://docs.gitlab.com/ce/ci/docker/README.html)
* [GitLab Container Registry](https://about.gitlab.com/2016/05/23/gitlab-container-registry/)

## Dockerfile Snippets

**Unattended install**

```sh
RUN apt-get -y update -qq \
    && DEBIAN_FRONTEND=noninteractive apt-get -y install WHATEVER \
    && … \
    && apt-get clean \
    && rm -rf /var/lib/lists/apt/*
```