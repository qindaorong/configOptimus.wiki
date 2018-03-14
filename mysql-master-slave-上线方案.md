## mysql master-slave 模型
![image](https://user-images.githubusercontent.com/28891263/36626381-a2816566-196c-11e8-8f48-93df2554a347.png)

## 上线方案步骤
* 在两台互相联通的服务器上安装统一版本的mysql服务，当前生产环境对应版本号为（5.6.38）
* 关闭生产环境服务
> **确保在搭建master-slave环境过程中没有数据库 crud操作。
* 在备份前锁定master数据库

  1.在master机器上登录mysql使用以下语句完成操作

  ```
  FLUSH TABLES WITH READ LOCK
  ```
  > **这个命令是全局读锁定，执行了命令之后所有库所有表都被锁定只读。一般都是用在数据库联机备份，这个时候数据库的写操作将被阻塞，读操作顺利进行

   解锁语句是：UNLOCK TABLES

  2.登录slave机器上的mysql，运行master上完成的备份文件，创建对应的同步数据库。

* 修改m-s机器上mysql配置文件
  - [ 配置文件修改 ](https://github.com/NextDeveloperTeam/NextMIS/wiki/mysql-master-slave)


* 在slave 机器上添加邮件发送配置

  1. 运行命令，添加邮件发送源配置
  ```
  > vim /etc/mail.rc
  ```
  
  2. 添加配置如下

```
set from=alan@nexttrucking.com.cn smtp="smtp.aliyun.com"
set smtp-auth-user="alan@nexttrucking.com.cn" smtp-auth-password="******"
set smtp-auth=login
```

* 在slave 机器上添加mysql监控

  1. 添加脚本文件mysql_slave.sh

  ```java
  #!/bin/sh
  # check_mysql_slave status
  # author www.osyunwei.com
  ip=enp0s3  #网卡名称
  mysql_binfile=/usr/local/mysql/bin/mysql
  mysql_user=root  #MySQL数据库账号
  mysql_pass=root  #密码
  mysql_sockfile=/var/lib/mysql/mysql.sock
  datetime=`date +"%Y-%m-%d/%H:%M:%S"`   #获取当前时间
  mysql_slave_logfile=/opt/app/mysql_shell/data/check_mysql_slave.log   #日志文件路径，必须提前创建好
  slave_ip=`sudo ifconfig $ip|grep "inet addr" | awk -F[:" "]+ '{print $4}'`
  status=$($mysql_binfile -u$mysql_user -p$mysql_pass -S $mysql_sockfile -e "show slave status\G" | grep -i "running")
  Slave_IO_Running=`echo $status | grep Slave_IO_Running | awk ' {print $2}'`
  Slave_SQL_Running=`echo $status | grep Slave_SQL_Running | awk '{print $2}'`
  if [ "$Slave_IO_Running" = "Yes" -a "$Slave_SQL_Running" = "Yes" ]
          then echo "$datetime $slave_ip Slave is Running!" >> $mysql_slave_logfile
  else
          echo " $datetime $slave_ip Slave is not running!" >> $mysql_slave_logfile
          echo "$datetime $slave_ip Slave is not running! " | mail -s "mysql server warning"  donald@nexttrucking.com.cn
          sudo service mysql start
  fi

  ```


  2. 将脚本文件添加到linux 计划执行任务中
     执行语句 cat /etc/crontab 
     ![image](https://user-images.githubusercontent.com/28891263/36626528-59440464-196f-11e8-9e8d-b27519d8bac5.png)
     在最后一行添加要执行的脚本文件
     开启定时任务
  
     ```
     [dev@devsvc05 mysql]# service crond reload
     Redirecting to /bin/systemctl reload  crond.service
     ```
 
 3.检查监控执行
   执行语句 cat /opt/app/mysql_shell/data/check_mysql_slave.log 
   ![image](https://user-images.githubusercontent.com/28891263/36626571-2b281ac4-1970-11e8-91fb-397dc03d9dd1.png)

   出现以上内容，表明配置成功。


* 完成配置后测试
  1. 创建表删除表m-s同步是否完成，预期结果同步
  2. 修改表中记录m-s是否同步，预期结果同步
  3. 存储过程，function是否同步创建删除修改，预期结果同步


* 启动生产环境多个服务。mysql ，backend服务，相关定时任务服务，邮件服务，cacheservice等

