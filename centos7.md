* 安装依赖包

```yum install -y yum-utils device-mapper-persistent-data lvm2```


* 添加Docker软件包源

```yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo```


* 更新yum包索引

```yum makecache fast```


* 列出可安装的版本

```yum list docker-ce --showduplicates|sort -r```


* 安装，如果不指定版本会自动安装最新版本

```yum install -y docker-ce-18.06.3.ce-3.el7```


* 调整国内镜像仓库，修改配置文件

```vim /etc/docker/daemon.json```

```
{
  "registry-mirrors": ["https://registry.docker-cn.com","https://docker.mirrors.ustc.edu.cn"]
}
```
