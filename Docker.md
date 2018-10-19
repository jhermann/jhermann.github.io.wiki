[[Kubernetes]] · [Katacoda Docker](https://www.katacoda.com/courses/docker)

## Common Commands

 * https://www.calazan.com/docker-cleanup-commands/

Command | Description
:---- | :----
docker images | List all locally cached images.
docker ps | List all running containers.
docker stats | Display a watch-like panel with container KPIs.
docker info | Show general system-wide information about the local docker installation.
docker system df | Show used and reclaimable resources.
docker system prune | Reclaim unused resources (will prompt for confirmation).
docker volume create --name ‹name› | Create shared volumes.
docker pull ‹image› | Download an image into the local cache.
docker inspect ‹name› | Show info about one specific (named) container.
docker top ‹name› | List processes *within* a running container.
docker exec -it ‹name› /bin/bash | Open a shell.
journalctl -u docker.service \| lnav | Fancy Docker daemon log

``docker inspect``

    $ docker inspect \
	  -f '{{.Config.Hostname}}'$'\t''{{.NetworkSettings.Networks.bridge.IPAddress}}' \
	  $(docker ps -q)
    d11b035211d7	192.168.122.3
    264efbbebd71	192.168.122.2
    $ docker inspect -f '{{ json .Config.Env }}' 264efbbebd71 | python -m json.tool
    [
        "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
    ]


## Tooling

* [GitLab CI Docker Integration](https://docs.gitlab.com/ce/ci/docker/README.html)
* [GitLab Container Registry](https://about.gitlab.com/2016/05/23/gitlab-container-registry/)
* [bcicen/ctop](https://github.com/bcicen/ctop) – Top-like interface for container metrics
* [justone/dockviz](https://github.com/justone/dockviz) – Visualizing Docker data


## Container ⇔ Host Data Exchange

Exchange data in `$PWD` with a container via a volume:

    docker run --rm -it -u $(id -u):$(id -g) --userns host \
               -v "${PWD}:/data" -w "/data" debian:8 touch testfile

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


## Installation
See https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-using-the-repository

### Ubuntu Xenial + Bionic

```sh
apt-get install linux-image-extra-$(uname -r)  # NOT on Bionic!
apt-get install -yy curl apt-transport-https ca-certificates software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# use "edge" for monthly, or "testing" for danger seekers
echo >/etc/apt/sources.list.d/docker.list \
     "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

apt-get update
apt-get purge docker docker.io lxc-docker docker-engine

apt-get install -yy docker-ce
service docker start
docker run hello-world

# docker group (be sure to know the security implications)
groupadd docker
adduser ADMIN_USER docker

# In user shell (first install `pipsi`)
pipsi install docker-compose
```

## Relocate the Data Storage
See https://docs.docker.com/engine/admin/systemd/
```sh
datadir=/mnt/data/docker
mkdir -p $datadir
chmod go=x $datadir

test -f /etc/docker/daemon.json || cat >$_ <<.
{
    "graph": "$datadir",
    "storage-driver": "overlay2",
    "icc": false,
    "userland-proxy": false,
    "bip": "100.64.0.0/16",
    "fixed-cidr": "100.65.0.0/17",
    "default-address-pools":[
        {"base": "100.65.0.0/16", "size": 24}
    ]
}
.
systemctl daemon-reload
systemctl restart docker
```

## Dockerfile Snippets

**DEB package install with UTF-8 locale**

```sh
ENV LANG=en_US.UTF-8
RUN env LANG=C apt-get update -qq \
    && env LANG=C DEBIAN_FRONTEND=noninteractive apt-get install \
        -yqq --no-install-recommends -o Dpkg::Options::=--force-unsafe-io \
        locales ca-certificates … \
    && echo "$LANG UTF-8" >/etc/locale.gen \
    && locale-gen --lang "$LANG" \
    && … \
    && apt-get clean \
    && rm -rf "/var/lib/lists/apt"/*
```

## Other Code Snippets
### Docker Detection
```python
@memoize
def in_container():
    """Are we running in a (Docker) container?"""
    pid1_cgroups = '/proc/1/cgroup'
    if not os.path.exists(pid1_cgroups):
        return False

    try:
        with open(pid1_cgroups) as handle:
            cgroups = [x.strip() for x in handle]
        return not any(x.endswith(':/') or x.endswith(':/init.scope') for x in cgroups)
    except EnvironmentError:
        return True  # Assume we run in a restricted environment
```

## Links
* https://developer.atlassian.com/blog/2015/03/docker-systemd-socket-activation/