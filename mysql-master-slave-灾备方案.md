## 灾备情景评估
硬件问题，停电，网络环境等人为或者不可抗因素造成的mysql master-slave数据库不同步问题。目前在网上有3种解决方案。根据nexttrucking的业务场景和服务特殊需求，建议采用2种方案确保数据库一致性。


## 灾备方案罗列
* 重新搭建mysql m-s框架

  这是最直接的解决方案，使用场景是MYSQL因为业务需要，版本需要更新。**一般的数据不同步现象不需要启用次方案**。

  执行步骤请参考[ mysql master-slave 配置修改 ](https://github.com/NextDeveloperTeam/NextMIS/wiki/mysql-master-slave)


* 锁定Master表数据源，手动做数据平衡，完成后开启m-s框架。（推荐）
  
  对于突发M-S数据不同步现象执行方案，方法简单，同步速度快。

  一般对同步性要求较高的服务都是采用这个灾备机制。可以在较短的时间完成M-S数据同步。


## nexttrucking mysql M-S同步状态检查
1.  登录slave库，运行命令 show slave status\G
```
mysql> show slave status\G
```
2.  检查一下参数：

**Seconds_Behind_Master** 如果为0，则表示主从同步不延时，反之同步延时。

**Read_Master_Log_Pos** 读取的masterbin-log执行位置（理论上应该和master上的show master status\G 中的数据一致）

**Exec_Master_Log_Pos** slave执行的masterbin-log位置（如果同步应该和Read_Master_Log_Pos一致）


## nexttrucking mysql M-S手动数据同步数据操作流程

* 关闭从数据库同步

  登录slave机器mysql 运行命令

```
mysql> stop slave;  #关闭Slave
```

* 在slave机器执行以下命令，完成对Master数据库的备份
```
mysqldump -h192.168.0.204 -uroot -proot --databases nextdemo_im > /opt/app/mysqlBack/nextdemo_im.bak;  
```

其中/opt/app/mysqlBack/nextdemo_im.bak 为备份master文件bnk文件路径。

192.168.0.204为devsvc04机器地址，-uroot （用户名）-proot（密码） --databases nextdemo_im（备份数据库）

* 完成对master数据库备份后，运行一下命令，完成数据同步。
```
mysql -h127.0.0.1 -uroot -proot nextdemo_im < /opt/app/mysqlBack/nextdemo_im.bak; 
```

其中/opt/app/mysqlBack/nextdemo_im.bak 为备份master文件bnk文件路径。

127.0.0.1为本机机器地址，-uroot （用户名）-proot（密码） --databases nextdemo_im（备份数据库）

* 以上命令执行完毕后，再次开启slave同步

```
mysql> start slave;  #开启Slave
```

* 测试

  测试流程参照配置mysql搭建master-slave测试用例