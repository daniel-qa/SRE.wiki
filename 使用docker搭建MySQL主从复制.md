# [mysql主從複製說明](https://github.com/daniel-qa/SRE/wiki/mysql%E4%B8%BB%E5%BE%9E%E8%A4%87%E8%A3%BD%E8%AA%AA%E6%98%8E)
# [使用docker搭建MySQL主从复制](https://www.cnblogs.com/ludangxin/p/16358928.html)

## Master节点
1. 创建mysql文件夹并进入文件夹（文件夹名称mysql）
2. 创建docker-compose文件内容如下

> [docker-compose.yml](https://github.com/daniel-qa/SRE/blob/master/Database%20Manage/Mysql-Master-Slave/master-db/docker-compose.yml)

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
1. 创建mysql文件夹并进入文件夹（文件夹名称mysql）
2. 创建docker-compose文件内容如下

> [docker-compose.yml](https://github.com/daniel-qa/SRE/blob/master/Database%20Manage/Mysql-Master-Slave/slave-db/docker-compose.yml)

my.cnf添加的内容如下
```
[mysqld]
server-id=2
relay_log=relay-log
#开启只读 意味着当前的数据库用作读，当然这也只会影响到非root的用户，如果使用root用户操作本库是不会有影响的
read_only=ON
```

* 设置完成后启动 salve server，连接slave并关联master节点

> MASTER_HOST：直接使用container_name 或 IP
```
CHANGE MASTER TO MASTER_HOST='192.168.1.215',
			MASTER_PORT=3306,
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


## 問題檢測
***
> Fatal error: The slave I/O thread stops because master and slave have equal MySQL server UUIDs; these UUIDs must be different for replication to work. 
### 

* master、slave 確定沒有重複
```
show variables like 'server_id';
```

* 檢查 auto.conf
```
$ vim /var/lib/mysql/auto.conf

[auto]                                                                                                            
server-uuid=ccc69a92-9419-11e5-9344-001c420b1b11
```
原因是因為在實作複寫機制的時候偷懶直接將 Master clone 虛擬機一份成 Slave 所以連裡面的資料都複製了！

如果你是直接複製 /var/lib/mysql 到 Slave 也會有相同的問題

解決的方式就是將 auto.conf 移除在重新啟動一次！
```
$ rm /var/lib/mysql/auto.conf
$ service mysqld restart
```
***
> handler error HA_ERR_FOUND_DUPP_KEY

解決辦法就是整個把這台 Slave 重置！

重置方式如下：
```
1. 使用 root 管理員角色登入，先把 MySQL Slave 停止，輸入 stop slave;
2. 重置 MySQL Slave，輸入 reset slave;
3. 登出，刪除 MySQL 資料夾內的 relay-bin 檔案與 binlog 檔案
4. 匯出 Master 資料庫，並同時取得當前 Master Binlog 檔案的名稱 mysql-bin.xxxxxx 與讀寫位置，
   輸入 SHOW MASTER STATUS\G 查詢，並記錄下來（如下圖）
```
![](https://github.com/daniel-qa/SRE/blob/master/PIC/show_master_status.png?raw=true)

```
5. 把資料庫匯出的檔案移至 Slave 主機，使用指令清除當前脫鉤的資料庫並重新匯入 Master 最新的資料庫版本。
6. 匯入完成後，登入 Slave 的 MySQL 輸入指令： 
CHANGE MASTER TO MASTER_HOST='Master主機位置', MASTER_USER='主從架構使用者帳號', MASTER_PASSWORD='主從架構使用者密碼', MASTER_LOG_FILE='m1ysql-bin.檔案編號', MASTER_LOG_POS=檔案讀取序列號;
7. 重新啟動 Slave 輸入： start slave;
8. 確認同步狀態： SHOW SLAVE STATUS\G，如果沒看到任何 Error 資訊，就代表成功囉！
```
* ex
```
CHANGE MASTER TO MASTER_HOST='192.168.1.215', MASTER_USER='slave', MASTER_PASSWORD='123456', 
MASTER_LOG_FILE='m1ysql-bin.檔案編號', MASTER_LOG_POS=檔案讀取序列號;
```

***
## 驗證有效
>Last_IO_Errno: 1236 Last_IO_Error: Got fatal error 1236 from master when reading data from binary log: 'Could not find first log file name in binary log index file'
* 解決方式
```
*從庫
停止主從關係
mysql>stop slave;

*主庫
重新整理binlog日誌
mysql>flush logs;
檢視binlog和pos號
mysql>show master status;
例：mysql-bin.000015,pos為120。

*從庫
執行命令，使binlog和pos對應主庫
mysql>change master to master_log_file='mysql-bin.000015',master_log_pos=150;
開啟主從服務
mysql>start slave;
檢視主從狀態
mysql>show slave status\G;

如果這時的IO執行緒還為NO，還報error1236，可能是因為主庫伺服器重啟所致，找不到binlog的pos號。
或者因為binlog過舊，因為binlog日誌預設設定為保留七天。

```
***
> 记录删除失败
> 在master上删除一条记录，而slave上找不到
>
```
Last_SQL_Error: Could not execute Delete_rows event on table hcy.t1;
Can't find record in 't1',
Error_code: 1032; handler error HA_ERR_KEY_NOT_FOUND;
the event's master log mysql-bin.000006, end_log_pos 254
```
解决方法：master要删除一条记录，而slave上找不到报错，这种情况主都已经删除了，那么从机可以直接跳过。
```
stop slave;set global sql_slave_skip_counter=1;start slave;
```
P.S 如果这种情况很多，需要针对这种错误专门写相关脚本。

* [主键重复的排除](https://github.com/daniel-qa/SRE/wiki/%E4%B8%BB%E9%94%AE%E9%87%8D%E5%A4%8D)

## 補充:
***

binary log是以mysql-bin开头的，然后点后面是binary log的序号。

## 查看 log-bin 參數

1. 由 my.cnf 查看 log-bin参数
```
[mysql@redhat6 ~]$ grep "log-bin" /etc/my.cnf 
```
輸出
```
log-bin=/mysql/data/mysql-bin/mysql-bin   #定义binary log所在的目录及bin log以什么名字开始。
#log-bin=mysql-bin
```
2.在mysql数据库中，查看log_bin系统变量的设置
```
mysql> show variables like 'log_bin';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| log_bin       | ON    |
+---------------+-------+
1 row in set (0.00 sec)
```
以上的设置，表示数据库已经开启了binary log.


* flush logs命令的作用就是关闭当前使用的binary log，然后打开一个新的binary log文件，文件的序号加1.
***
* 確保資料庫一致性，可在 Master Database 先 lock table , 再進行 dump, 再 unlock

 FLUSH TABLES WITH READ LOCK简称(FTWRL)
```
FLUSH TABLES WITH READ LOCK; 
```
檢查 Master狀態， show master status; 再執行 mysqldump , 

匯入完成後，再執行 解鎖表

```
unlock tables;
```



