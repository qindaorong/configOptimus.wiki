## Mysql 开启bin-log 

### 操作步骤
- 修改'C:\ProgramData\MySQL\MySQL Server 5.6' 目录下，修改‘my.ini’：
    ```html
          # Binary Logging.
          # log-bin
          log-bin=｛自定义要保存位置｝
          binlog-do-db=｛自定义要开启binlog记录的数据库名称｝
          expire_logs_days=｛自定义binlog文件保存时间｝
        
          innodb_flush_log_at_trx_commit=1
          sync_binlog=1
        
          # Server Id. 
          server-id={建议本机地址最后3位数字} 
    ```   
  
- 重启mysql：
    ```java
      service mysqld restart
    ```    

###参数说明：
* server-id M-S集群机器唯一标识，建议使用ip
* log-bin 开启M-S日志,可以指定保存路径，默认保存在mysql主目录data文件夹下
   > **log-bin=D:\mysql_bin_log\mysql-bin**， D:\mysql_bin_log路径需要提前创建
* binlog-do-db 需要同步的数据库名称（nexttrucking）
* expire_logs_days binlog过期清理时间，建议为15天
* skip-grant-tables 跳过权限表（备份用）
* innodb_flush_log_at_trx_commit 磁盘写入策略
   1. 如果innodb_flush_log_at_trx_commit设置为0，log buffer将每秒一次地写入log file中，并且log file的flush(刷到磁盘)操作同时进行.该模式下，在事务提交的时候，不会主动触发写入磁盘的操作。
   2. 如果innodb_flush_log_at_trx_commit设置为1，每次事务提交时MySQL都会把log buffer的数据写入log file，并且flush(刷到磁盘)中去。
   3. 如果innodb_flush_log_at_trx_commit设置为2，每次事务提交时MySQL都会把log buffer的数据写入log file.但是flush(刷到磁盘)。

* sync_binlog  数据安全性参数
   1. sync_binlog 的默认值是0，像操作系统刷其他文件的机制一样，MySQL不会同步到磁盘中去而是依赖操作系统来刷新binary log。
   2. 当sync_binlog =N (N>0) ，MySQL 在每写 N次 二进制日志binary log时，会使用fdatasync()函数将它的写二进制日志binary log同步到磁盘中去。

> **官网上对于 innodb_flush_log_at_trx_commit 和sync_binlog 的建议如下：**
For the greatest possible durability and consistency in a replication setup using InnoDB with transactions, you should use innodb_flush_log_at_trx_commit=1 and sync_binlog=1 in the master my.cnf file.

- [ mysql官网描述 ](https://dev.mysql.com/doc/refman/5.6/en/replication-howto-masterbaseconfig.html)



