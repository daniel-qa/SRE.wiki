# Mysql 資料庫

## 資料庫備援機制

[MySQL 主从同步方式](https://www.cnblogs.com/linguoguo/p/15795594.html)
mysql 主从同步三种模式：异步复制、半同步复制、全同步复制

### 异步复制
优势是性能好，缺点是数据的安全性比较差。在某一刻主从之间的数据差异可能较大，主机挂掉之后从机接管，可能会丢失一部分数据。

### 半同步复制
半同步复制的优点是数据的安全性好，缺点是性能比异步复制稍低。

### 全同步复制
全同步复制的数据一致性最好，但是性能也是最差的。

## 使用docker搭建MySQL主从复制
https://ost.51cto.com/posts/11591

![Mysql Replication 架構圖](https://github.com/daniel-qa/SRE/blob/master/PIC/Mysql_Replication.jpg?raw=true)

在主庫(master)提交事務後會記錄在binlog中，之後主庫(master)傳送binlog到從庫(slave)的relaylog，從庫(slave)會開始做資料的變更操作。

Relaylog與binlog檔案格式、內容都一樣，不同在於從庫在執行完relaylog的SQL之後，會自己刪除當前的relaylog，為了保證從庫crash重啟後I/O與SQL thread能知道從哪裡開始複製，MySQL會建立master.info和relay-log.info來記錄複製進度。
Master.info紀錄i/o thread讀取binlog的進度。
Relay-log.info紀錄sql thread讀取relay log的進度。


### 建立MySQL Replication

* 首先必須先建立兩台MySQL Server完成，完成後開始設定MySQL Replication。

(我們會透過這個用戶來完成replication動作)
[使用 docker-compose 範例](https://github.com/daniel-qa/Docker-Compose/blob/main/mysql_phpmyadmin/docker-compose.yml)

* 在Master增添下列參數至my.cnf登入檔

/etc/my.cnf

p.s 注意資料權限要為 mysql:mysql
```
[mysqld]
server-id=1
log-bin=/mysql/binlog/mybin

default-authentication-plugin=mysql_native_password
```

* 建立Replication使用者
(我們會透過這個用戶來完成replication動作)
```
create user 'rep'@'%' identified by 'rep';
grant replication slave on *.* to 'rep'@'%';
```




***
# 問題處理

## docker 安裝mysql 啟動報錯 mysql-bin.index not found (Errcode: 13 - Permission denied)

### 問題分析

```
[mysqld]
lower_case_table_names=1

log-bin=/var/lib/mysql/mysql-bin
binlog-format=ROW
server_id=123456
```


看到報錯第一行File ‘./mysql-bin.index’ not found (Errcode: 13 - Permission denied)，知道是mysql使用者對[資料庫](https://www.796t.com/category.php?cid=15)目錄內的所有檔案不具有寫的許可權，按照常規的解決辦法是
chown mysql:mysql -R /var/lib/mysql
但是現在我是通過docker啟動的MySQL，就無法控制這個問題了

### 解決辦法
知道了原因，我想到的辦法是在第一次啟動時my.cnf不加入那三行，只保留下面的內容

```
[mysqld]
lower_case_table_names=1
```
然後docker-compose start mysql啟動後執行下面的三步操作
```
docker exec mysql bash -c "echo 'log-bin=/var/lib/mysql/mysql-bin' >> /etc/mysql/my.cnf"
docker exec mysql bash -c "echo 'binlog-format=ROW' >> /etc/mysql/my.cnf"
docker exec mysql bash -c "echo 'server_id=123456' >> /etc/mysql/my.cnf"
```
通過這種辦法寫入後，在執行 **docker-compose restart mysql** 就不會再報錯，這時候查詢show variables like 'log_bin%'，binlog已經正常啟用




***

## Slave 設定 Master

[CHANGE MASTER指令](https://dev.mysql.com/doc/refman/8.0/en/change-master-to.html]
```
CHANGE MASTER TO MASTER_HOST='192.168.0.233',
			MASTER_PORT=8094,
			MASTER_USER='slave',
			MASTER_PASSWORD='123456';
```