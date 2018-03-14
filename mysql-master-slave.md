## Linux 环境下 mysql master-slave 模型
搭建步骤:
* 2台在一个网路环境中的机器。
* 机器上安装了同一个版本的MYSQL服务（5.6.38）

## mysql安装
这里不再赘述，请自行google如何安装。


## replication优点
replication功能的优点很明显，将一台数据库上的数据复制到多台数据库中，组成一个mysql集群，对外服务的mysql从一台变成多台，减少了一台数据库上的负载压力，提高了整体的处理性能，而由于数据复制的延迟很低，数据可靠性也能得到保证，进而还可以实现读写分离。


## replication的实现原理
replication实现异步的将一台mysql（master）的数据复制到另一个mysql（slave）中，这整个过程是由三个线程来完成的，slave端有sql和IO两个线程，剩下了一个IO线程在master端。

要实现replication功能必须在master端打开binary log，因为整个复制过程就是slave从master端获取该日志然后顺序执行该日志中的操作而实现数据的复制。要在master端打开binary log功能可以通过在启动mysql时使用“—log-bin”参数，或者在my.cnf配置文件中的mysqld参数组增加“log-bin”参数项。

## replication过程
* slave端的io线程连接上master，并请求相应的binary log日志内容。
  MySQL Server 有四种类型的日志——Error Log、General Query Log、Binary Log 和 Slow Query Log。
  1. Error Log，记录 mysqld 的一些错误。
  2. General Query Log，一般查询日志，记录 mysqld 正在做的事情，比如客户端的连接和断开、来自客户端每条 Sql Statement 记录信息。
  3. Binlog ，包含了一些事件，这些事件描述了数据库的改动，如建表、数据改动等。（Binlog 就有了两个重要的用途——复制和恢复。比如主从表的复
  制，和备份恢复什么的。）
  4. Slow Query Log，查询日志，记录一些查询比较慢的 SQL 语句——这种日志非常常用，主要是给开发者调优用的
  
    mysql master slave replication 选用的是Binlog 。
  
* master接收到slave的日志请求后，负责复制的io线程根据请求去读取相应的日志文件内容，并将数据返回给slave的io线程。返回的数据除了包含日志内容外，还返回本次读取的binary log日志文件名称和内容在文件中的位置，以便下次接着从上次读取的位置接着往下读取。
* slave的io线程接收到数据以后，将接收到的数据追加到slave端的relay log文件（mysql-relay-bin.xxxx）中，并将数据中的有关master端的bin-log文件名和位置记录到master-info文件中。
* slave的sql线程检测到relay log中增加了新内容后，会马上解析log中的内容成相应的query，并执行。达到的效果就是保证slave和master的数据一致。


## 搭建 mysql master-slave[devsvc04(M),devsvc05(S)]
####  修改master机器配置文件,当前环境为devsvc04机器下 **sudo vim /etc/my.cnf**
添加以下内容：
```
server-id=204
log-bin=mysql-bin
binlog-do-db=nextdemo_im
```
* server-id M-S集群机器唯一标识，建议使用ip
* log-bin 开启M-S日志
  由于log-bin是记录master数据库的操作的日志性记录，所以其会随着时间的积累日志size会越来越大，我们必须要定期对其做清理，MYSQL为我们提供了自动清理的配置，以及单个日志大小的配置配置方法如下：
  1. 通过binlog参数（expire_logs_days ）来实现mysql自动删除binlog
   ```
   mysql> show binary logs;
   mysql> show variables like 'expire_logs_days';      //该参数表示binlog日志自动删除/过期的天数，默认值为0，表示不自动删除
   mysql> set global expire_logs_days=7;        //表示日志保留7天，7天后就自动过期
   ```
  2. my.cnf配置
    ```
   [root@huqniupc ~]# vim /etc/my.cnf  //修改expire_logs_days,x是自动删除的天数，一般将x设置为短点，如10
   expire_logs_days = x  //二进制日志自动删除的天数。默认值为0,表示“没有自动删除”
   ``` 


* binlog-do-db 需要同步的数据库名称

#### 重启MySQL
```
service mysqld restart
```

#### 登录MySQL赋予从库权限账号,允许用户在主库上读取日志,命令如下：

同步帐号slaveuser，密码：123456，地址IP：192.168.0.205 。
```
grant file  on *.* to slaveuser@192.168.0.205 identified by '123456';
grant replication slave on *.* to slaveuser@192.168.0.205 identified by '123456';
flush privileges;
```
#### 重启MySQL,登录MySQL,显示主库信息，如下图
![image](https://user-images.githubusercontent.com/28891263/36529703-15c0c0aa-17f4-11e8-8185-165f69cc1c3a.png)

> **这里的 File 、Position 是在配置Salve的时候要使用到的，Binlog_Do_DB表示要同步的数据库，Binlog_Ignore_DB 表示Ignore的数据库，这些都是在配置的时候进行指定的，到此主库配置基本完成。


####  修改slave机器配置文件,当前环境为devsvc05机器下 **sudo vim /etc/my.cnf**
添加一下数据
```
log-bin=mysql-bin
server-id=205
binlog-ignore-db=information_schema
binlog-ignore-db=cluster
binlog-ignore-db=mysql
replicate-do-db=nextdemo_im
replicate-ignore-db=mysql
log-slave-updates
slave-skip-errors=all
slave-net-timeout=60
```
#### 重启数据库并执行以下命令
```
mysql> stop slave;  #关闭Slave
mysql> change master to master_host='192.168.0.204',master_user='slaveuser',master_password='123456',master_log_file='mysql-bin.000002',master_log_pos=120,MASTER_CONNECT_RETRY=5;
mysql> start slave;  #开启Slave
```

####  设置Slave库为只读数据库
登录slave库运行以下语句
```
mysql> set global read_only=1;  
```
####  查看Slave信息
```
mysql> show slave status \G;
```
出现以下显示，说明配置正确.

![image](https://user-images.githubusercontent.com/28891263/36530589-6de6c7dc-17f6-11e8-8270-1f61d206e8fb.png)


####  测试
* master中数据修改，检查slave数据库对应表属否同步修改。
期望同步修改。

* slave中修改，master中表数据是否修改。
期望不修改。

* 测试代码分支
origin/feature/dataSources/20180223

