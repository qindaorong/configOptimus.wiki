## 上线方案
>**Exemple 233单点Redis的数据需要同步至devsvc01上的redis-develop Master节点上**

1.准备好Master、Slave、哨兵服务
2.在233服务器redis命令行输入以下命令保存持久化数据文件
```
>  save
```
当命令行窗口出现“OK”之后即持久化数据完成(此种方式为RDB持久化方式，默认文件名称是dump.rdb).
3.在devsvc01和devsvc02和devsvc03的redis-develop同级目录中分别执行以下命令
```
>  ps -ef | grep redis-sentinel
    ## stop redis sentinel
>  ps -ef | grep redis-server | grep -v grep | awk ‘{print $2}’ | xargs kill -9
```
4.在devsvc01 Master redis-develop同级目录中执行以下命令
```
    ## stop redis server
>  redis-current/src/redis-cli -h devsvc01 -p 6000 shutdown
```
5.在devsvc01 Master redis-develop同级目录中执行以下命令
```
    ## copy 233 rdb dump.rdb file to redis-develop/data
>  scp user@192.168.0.233:[dump.rdb file path] data/
```
6.在devsvc01 Master redis-develop同级目录中执行以下命令
```
>  nohup redis-current/src/redis-server redis-develop/config/redis.conf >> redis-develop/logs/redis.out &
```
7.在devsvc01和devsvc02和devsvc03的redis-develop同级目录中分别执行以下命令
```
>  nohup redis-current/src/redis-sentinel redis-develop/config/sentinel.conf >> redis-develop/logs/sentinel.out &
```
