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
exit # leave sudo, check your user can run dockers
docker run hello-world
```

