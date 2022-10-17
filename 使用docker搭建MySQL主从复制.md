# 使用docker搭建MySQL主从复制

## Master节点
1 .创建mysql文件夹并进入文件夹（文件夹名称mysql）
2. 创建docker-compose文件内容如下

[docker-compose.yml](https://github.com/daniel-qa/SRE/blob/master/Database%20Manage/Mysql-Master-Slave/master-db/docker-compose.yml)

* 注意：因为要把配置文件挂在到服务中去，所以要先把容器中的配置文件copy到宿主机上


* 因为当前conf目录中的my.cnf还是个link，所以直接使用当前目录中的备份文件作为主要的配置文件
```
 $ mv my.cnf.fallback my.cnf
```

3. 修改配置文件my.cnf
```
[mysqld]
log-bin=mysql-bin
server-id=1
expire-logs-days = 7
binlog-ignore-db=information_schema
binlog-ignore-db=performation_schema
binlog-ignore-db=sys
```

4. 启动docker-compose 的 mysql服务

5. 服务启动完毕后，创建用于同步的用户并授权

> 创建的用户名称为slave密码为123456
```
CREATE USER 'slave' @'%' IDENTIFIED BY '123456';
GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'slave' @'%';
#刷新权限
FLUSH PRIVILEGES;
```

6. 查看master状态信息
```
SHOW MASTER STATUS;
#查看Mater数据有哪些slave
select * from information_schema.processlist as p where p.command = 'Binlog Dump'; 
```


## Slave节点
1 .创建mysql文件夹并进入文件夹（文件夹名称mysql）
2. 创建docker-compose文件内容如下
[docker-compose.yml](https://github.com/daniel-qa/SRE/blob/master/Database%20Manage/Mysql-Master-Slave/slave-db/docker-compose.yml)

my.cnf添加的内容如下
```
[mysqld]
server-id=2
relay_log=relay-log
#开启只读 意味着当前的数据库用作读，当然这也只会影响到非root的用户，如果使用root用户操作本库是不会有影响的
read_only=ON
```

* 设置完成后启动salve server，连接slave并关联master节点

> MASTER_HOST：直接使用container_name
> MASTER_LOG_FILE/MASTER_LOG_POS：直接使用安装master步骤中的最后一步的值，其实就是指定同步的bin-log文件名称和Offset
```
CHANGE MASTER TO MASTER_HOST='192.168.0.233',
			MASTER_PORT=8094,
			MASTER_USER='slave',
			MASTER_PASSWORD='123456';
```

* 管理完成后 启动salve
```
START SLAVE;
```
* 最后查看slave status
```
SHOW SLAVE STATUS;
```


## 验证
在master上创建test数据库并创建user表，刷新查看salve库，出现了对应的库表