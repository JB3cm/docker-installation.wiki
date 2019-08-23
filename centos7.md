* 安装依赖包
`yum install -y yum-utils device-mapper-persistent-data lvm2`

* 添加Docker软件包源
`yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`


* 更新yum包索引
`yum makecache fast`

* 指定版本安装
`yum list docker-ce --showduplicates|sort -r  `

`# 例如`
`yum install docker-ce-18.06.3.ce-3.el7 -y`

如果不知道原则哪个版本好，直接  yum install docker-ce -y 确认安装时自动制定最高版本

* 调整国内镜像仓库，修改配置文件
`vim /etc/docker/daemon.json`

`{`
  `"registry-mirrors": ["https://registry.docker-cn.com","https://docker.mirrors.ustc.edu.cn"]`
`}`
