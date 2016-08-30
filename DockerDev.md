# Installing and testing Docker

Docker needs Centos7

https://docs.docker.com/engine/installation/linux/centos/

```sh
sudo su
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

# Building images

https://docs.docker.com/engine/tutorials/dockerimages/