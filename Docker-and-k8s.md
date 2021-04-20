## docker
基本概念：宿主host、仓库repository、镜像image、容器container、Dockerfile、容器编排  
用Docker的时候，一般是一个容器只包含一个程序项目，关于这个程序的监控、健康等内容，在容器外通过k8s等集群管理去做，所以容器本身只需要保证自己的程序能够运行起来就行了。

### 安装Docker
Follow the section _Install using the repository_ from [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)  
Follow [Post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/)  
More: [Get Started](https://docs.docker.com/get-started/), [Python-specific getting started guide](https://docs.docker.com/language/python/)  
```
# manage docker as a non-root user  
sudo usermod -aG docker dejavu
# manage docker service
sudo systemctl enable|status|start|stop docker
```
注册docker hub账号  
配置[阿里云容器镜像加速器](https://cr.console.aliyun.com/cn-hangzhou/instances/mirrors)  
使用阿里云容器镜像仓库  

### Docker常用命令
```
docker version
docker info
docker-compose version

docker search python:3.7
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

### docker-compose  
把所有的容器编排方式写在一个文件里，然后通过docker-compose up命令，就可以把一套的容器按照你的编排全部启动起来。  
适合个人使用，企业级使用k8s  


## k8s
### 本地环境搭建
microk8s：在纯linux环境时推荐  
minikube：在含Windows或者macOS时推荐  

## 推荐
基于ubuntu LTS image，安装python最新版，做自己的镜像   
