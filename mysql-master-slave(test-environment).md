## Windows 环境下 mysql master-slave 模型
* 搭建机器。
  1.  52.52.213.224(主)
  2.  54.215.231.55(从)
* 机器上安装了同一个版本的MYSQL服务（mysql 5.7.17-log MYSQL Community Server）
* 打通两台机器的服务端口
  1.  在AWS服务台，给52.52.213.224机器添加对54.215.231.55访问3306机器的安全例外。
  2.  登录52.52.213.224，在 widows server 2012 中添加对3306端口的开放权限。
  3.  在54.215.231.55机器上打开telnet 命令功能，并测试是否可以访问52.52.213.224机器的3306端口。


## mysql安装
在54.215.231.55机器上安装mysql 5.7.17-log MYSQL Community Server。和52.52.213.224机器上mysql保持版本统一。

## 搭建 mysql master-slave环境 [52.52.213.224(M),54.215.231.55(S)]

####  修改master机器配置文件,test环境为 **C:\ProgramData\MySQL\MySQL Server 5.7\my.ini**
添加以下内容：
```
# Binary Logging.
# log-bin
log-bin=mysql-bin
binlog-do-db=nexttest
expire_logs_days = 7
skip-grant-tables
innodb_flush_log_at_trx_commit=1
sync_binlog=1


# Error Logging.
log-error="WIN-J4MS5L9Q037.err"

# Server Id.
server-id=224
```
* server-id M-S集群机器唯一标识，建议使用ip
* log-bin 开启M-S日志,可以指定保存路径，默认保存在mysql主目录data文件夹下
> **log-bin=D:\mysql_bin_log\mysql-bin， D:\mysql_bin_log路径需要提前创建
* binlog-do-db 需要同步的数据库名称（nexttest）
* expire_logs_days binlog过期清理时间，默认为7天
* skip-grant-tables 跳过权限表（备份用）
* innodb_flush_log_at_trx_commit 磁盘写入策略
   1. 如果innodb_flush_log_at_trx_commit设置为0，log buffer将每秒一次地写入log file中，并且log file的flush(刷到磁盘)操作同时进行.该模式下，在事务提交的时候，不会主动触发写入磁盘的操作。
   2. 如果innodb_flush_log_at_trx_commit设置为1，每次事务提交时MySQL都会把log buffer的数据写入log file，并且flush(刷到磁盘)中去。
   3. 如果innodb_flush_log_at_trx_commit设置为2，每次事务提交时MySQL都会把log buffer的数据写入log file.但是flush(刷到磁盘)。

* sync_binlog  **sync_binlog 的默认值是0，像操作系统刷其他文件的机制一样，MySQL不会同步到磁盘中去而是依赖操作系统来刷新binary log。**
**当sync_binlog =N (N>0) ，MySQL 在每写 N次 二进制日志binary log时，会使用fdatasync()函数将它的写二进制日志binary log同步到磁盘中去。**


#### master机器重启MySQL
```
service mysqld restart
```
#### master机器MySQL赋予从库权限账号,允许用户在主库上读取日志,命令如下：

同步帐号slaveuser，密码：123456，地址IP：54.215.231.55 。

```
grant file  on *.* to slaveuser@54.215.231.55 identified by '123456';
grant replication slave on *.* to slaveuser@54.215.231.55 identified by '123456';
flush privileges;
```
执行命令：

```
mysql> show master status;
```

记录下表格中的File 和 Position字段，在做slave数据同步时需要用到。


####  修改slave机器配置文件,当前环境为54.215.231.55机器下 **D:\mysql\mysql-8.0.3-rc-winx64\my-default.ini**
添加一下数据
```
server-id=55
replicate-do-db=nexttext
binlog-ignore-db=information_schema
binlog-ignore-db=mysql
binlog-ignore-db=sys
binlog-ignore-db=performance_schema
replicate-ignore-db=mysql
log-slave-updates
slave-skip-errors=all
slave-net-timeout=60

read_only=1
super_read_only=1
```

#### 重启slave机器mysql并执行以下命令
```
mysql> stop slave;  #关闭Slave
mysql> change master to master_host='52.52.213.224',master_user='slaveuser',master_password='123456',master_log_file='mysql-bin.000002',master_log_pos=120,MASTER_CONNECT_RETRY=5; 
mysql> start slave;  #开启Slave
```

**master_log_fil ,master_log_pos 数据为 在master机器上执行show master status命令记录的数据**

####  查看Slave信息
```
mysql> show slave status \G;
```
主要检查以下属性:

 1. Seconds_Behind_Master 如果为0，则表示主从同步不延时，反之同步延时。
 2. Read_Master_Log_Pos 读取的masterbin-log执行位置（理论上应该和master上的show master status\G 中的数据一致）
 3. Exec_Master_Log_Pos slave执行的masterbin-log位置（如果同步应该和Read_Master_Log_Pos一致）
 4. Slave_IO_Running Slave同步线程是否开启（正常为YES）
 5. Slave_SQL_Running Slave同步sql是否执行（正常为YES）










