# 使用docker搭建MySQL主从复制


## master节点
1 .创建mysql文件夹并进入文件夹（文件夹名称mysql）

2. 创建docker-compose文件内容如下

[docker-compose.yml](https://github.com/daniel-qa/SRE/blob/master/Database%20Manage/Mysql-Master-Slave/master-db/docker-compose.yml)

* 注意：因为要把配置文件挂在到服务中去，所以要先把容器中的配置文件copy到宿主机上


## slave节点