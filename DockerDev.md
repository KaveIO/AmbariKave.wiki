# Installing and testing Docker

Docker needs Centos7

https://docs.docker.com/engine/installation/linux/centos/

```sh
sudo su
# link /var/lib/docker to a place with a lot of space
mkdir /home/docker
ln -s /home/docker /var/lib/docker
curl -fsSL https://get.docker.com/ | sh
service docker start
docker run hello-world
chkconfig docker on
groupadd docker
usermod -aG docker <user_name>
source /opt/KaveToolbox/pro/scripts/KaveEnv.sh
pip install docker-compose
exit # leave sudo, logout completely from your machine including killing vncserver -kill and putty
# then login again from scratch and check you can run docker
groups #should say docker
docker run hello-world
```

# Running an existing image

Starting an ubuntu 16 container running bash.
```sh
docker run -i -t ubuntu:16.04 /bin/bash
```

# Building images

https://docs.docker.com/engine/tutorials/dockerimages/

```
mkdir some-image-name
cd some-image-name
vi Dockerfile
...
docker build -t 'some-image-name' .
```

# Connecting to specific ports

https://deis.com/blog/2016/connecting-docker-containers-1/

```
docker run -it -p hostport:containerport ubuntu:16.04 /bin/bash
```

# Cleaning up

Each docker start/build creates potentially several copies of the filesystem in the docker home directory due to snapshotting, this can fill up really really fast, especially with large kavetoolbox installations.

To clean the space out, see:

https://techoverflow.net/blog/2013/10/22/docker-remove-all-images-and-containers/

```sh
# Delete all containers
docker rm $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)
```
