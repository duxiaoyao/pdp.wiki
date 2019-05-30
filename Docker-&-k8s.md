**安装Docker**  
Follow the section _Install using the repository_ from [Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)  
Follow [Post-installation steps for Linux](https://docs.docker.com/install/linux/linux-postinstall/)  
```
# manage docker as a non-root user  
sudo usermod -aG docker dejavu
# manage docker service
sudo systemctl enable|status|start|stop docker
```
注册docker hub账号  
配置[阿里云容器镜像加速器](https://cr.console.aliyun.com/cn-hangzhou/instances/mirrors)  
使用阿里云容器镜像仓库  

**Docker常用命令**  
```
docker version
docker info
docker-compose version

docker image pull ubuntu:bionic
docker image ls
docker image rm [imageName]
docker image inspect [imageName]

docker container ls
docker container ls -a
docker container run -it ubuntu bash
# 如果使用exit退出，那么在退出之后会关闭容器；如果要正常退出不关闭容器，请按Ctrl+P+Q进行退出容器
docker container start|stop|restart|logs [containerID]
docker container attach|logs|top [containerID]
docker container exec -it [containerID] /bin/bash
docker container kill [containID]
docker container rm [containerID]
docker container run --rm -it ubuntu bash
docker container cp [containID]:[/path/to/file] .
docker container inspect [containID]

docker image build -t [name:tag] .
docker login
docker image tag [imageName:imageTag] [username]/[repository]:[tag]
docker image push [username]/[repository]:[tag]
docker commit [container_id] [repository]:[tag]
```