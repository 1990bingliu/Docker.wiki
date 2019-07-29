## 关于ubuntu下的`docker` `docker.io` `docker-engine`
docker docker-engine docker.io 都是旧的版本，现在docker分为docker-ce社区版（免费）、docker-ee企业版（收费）

2017年的3月1号之后，Docker的版本命名开始发生变化，同时将CE版本和EE版本进行分开。

区别如下：
Docker社区版（CE）：为了开发人员或小团队创建基于容器的应用,与团队成员分享和自动化的开发管道。docker-ce提供了简单的安装和快速的安装，以便可以立即开始开发。docker-ce集成和优化，基础设施。（免费） 

Docker企业版（EE）：专为企业的发展和IT团队建立谁。docker-ee为企业提供最安全的容器平台，以应用为中心的平台。（付费）

具体参考docker官方： 

https://www.docker.com/community-edition


## Ubuntu 16.04 安装 Docker

1.选择国内的云服务商，这里选择阿里云为例
```
curl -sSL http://acs-public-mirror.oss-cn-hangzhou.aliyuncs.com/docker-engine/internet | sh -
```

2.安装所需要的包
```
sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual
```

3.添加使用 HTTPS 传输的软件包以及 CA 证书
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates
```

4.添加GPG密钥
```
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```

5.添加软件源
```
echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list
```

6.添加成功后更新软件包缓存
```
sudo apt-get update
```

7.安装docker
```
sudo apt-get install docker-engine
```

8.启动 docker
```
sudo systemctl enable docker
sudo systemctl start docker
```

## ubuntu 下安装docker-ce
1. 更新源，安装依赖
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
```
2. 添加阿里的GPGkey 
```
curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
```

3. 添加国阿里的安装源
```
sudo add-apt-repository "deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update
```

4. 开始安装docker ce
```
sudo apt-get install docker-ce
```
查看当前 docker的可安装版本 `apt-get madison docker-ce`

定本安装可这样 `sudo apt-get install docker-ce=17.06.2~ce-0~ubuntu`

5. 测试docker
```
sudo docker run hello-world
```

6. 镜像加速
国内网络拉取 Docker 镜像十分缓慢，可配置国内镜像源
新版的Docker使用 `/etc/docker/daemon.json`
```
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"]
}
```