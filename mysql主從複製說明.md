http://blog.itpub.net/29654823/viewspace-2128136/

mysql主從複製說明

一：mysql主从复制的流程，以及相关的进程。

1）关于复制的步骤：

整体上来说，复制有3个步骤：   

*  (1)    master将改变记录到二进制日志(binary log)中（这些记录叫做二进制日志事件，binary log events）；
*  (2)    slave将master的binary log events拷贝到它的中继日志(relay log)；
*  (3)    slave重做中继日志中的事件，将改变反映它自己的数据。


```
该过程的第一部分就是master记录二进制日志。在每个事务更新数据完成之前，master在二日志记录这些改变。
MySQL将事务串行的写入二进制日志，即使事务中的语句都是交叉执行的。在事件写入二进制日志完成后，master通知存储引擎提交事务。

下一步就是slave将master的binary log拷贝到它自己的中继日志。
首先，slave开始一个工作线程——I/O线程。
I/O线程在master上打开一个普通的连接，然后开始 binlog dump process。

Binlog dump process 从 master 的二进制日志中读取事件，如果已经跟上master，它会睡眠并等待master产生新的事件。
I/O线程将这些事件写入中继日志。

SQL slave thread（SQL从线程）处理该过程的最后一步。
SQL线程从中继日志读取事件，并重放其中的事件而更新slave的数据，使其与master中的数据一致。
只要该线程与I/O线程保持一致，中继日志通常会位于OS的缓存中，所以中继日志的开销很小。

此外，在 master中也有一个工作线程：和其它 MySQL 的连接一样，slave 在 master 中打开一个连接也会使得 master 开始一个线程。
复制过程有一个很重要的限制 —— 复制在 slave 上是串行化的，也就是说 master 上的并行更新操作不能在 slave上 并行操作。

```
2）关于复制的进程：

```
MySQL 使用3个线程来执行复制功能,其中1个在主服务器上，另两个在从服务器上。当发出 START SLAVE 时，
从服务器创建一个I/O线程，以连接主服务器并让它发送记录在其二进制日志中的语句。

主服务器创建一个线程将二进制日志中的内容发送到从服务器。
该线程可以识别为主服务器上 SHOW PROCESSLIST 的输出中的 Binlog Dump 线程。

从服务器I/O线程读取主服务器 Binlog Dump 线程发送的内容并将该数据拷贝到从服务器数据目录中的本地文件中，即中继日志。   

第3个线程是 SQL线程，是从服务器创建用于读取中继日志并执行日志中包含的更新。

有多个从服务器的主服务器创建为每个当前连接的从服务器创建一个线程；每个从服务器有自己的 I/O 和 SQL线程。
```

3）如何找到具体的sql和io进程的id号。

system user对应着从库的sql和io进程，因为我们的是主從复制，所以既有主服务器 Binlog Dump线程，还有从库的 sql 和 io进程，具体如下：

```
1）我们看到 Waiting for master to send event 的字样，说明这个进程是从库的 io进程，
   因为从服务器I/O线程就是读取主服务器 Binlog Dump线程发送的内容并将该数据拷贝到从服务器数据目录中的本地文件

2）我们看到 Slave has read all relay log; waiting for the slave I/O thread to update it，
   说明这个进程是从库的 sql进程，因为从库SQL线程，就是读取中继日志并执行日志中包含的更新。

3）我们看到 Master has sent all binlog to slave; waiting for binlog to be updated，
   说明这个进程是主库的 Binlog Dump，因为主库的Binlog Dump就是将二进制日志中的内容（binlog)发送到从服务器.
   并且主库的这个进程一般是由主库新建的特定的用户来完成的，我们这里是 info_syncer  用户。
```

```
Relay log，成中文，叫做中继日志


```