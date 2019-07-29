### 运行一个容器并返回结果
```
sudo docker run ubuntu:16.04 /bin/echo "hello world"
```

各个参数解析：
```
docker: Docker 的二进制执行文件。

run:与前面的 docker 组合来运行一个容器。

ubuntu:16.04指定要运行的镜像，Docker首先从本地主机上查找镜像是否存在，如果不存在，Docker 就会从镜像仓库 Docker Hub 下载公共镜像。

/bin/echo "Hello world": 在启动的容器里执行的命令
```

### 运行交互式的容器
