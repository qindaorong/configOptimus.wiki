## 部署

### Redis安装
1.https://redis.io/download 下载4.0.1版本的压缩包redis-4.0.1.tar.gz
2.将压缩包上传至Linux服务器的目录/opt/app下
3.解压压缩包  
```
> tar zvxf redis-4.0.1.tar.gz
```  
4.确保服务器安装gcc，若没有安装gcc，请使用以下命令进行安装  
```
> sudo yum install gcc
```
![image](https://user-images.githubusercontent.com/19883190/29866513-31df8114-8dab-11e7-9a0d-b3375e4aed07.png)    
5.进入解压出来的redis-4.0.1目录中，运行  
```
> make  
```  
![image](https://user-images.githubusercontent.com/19883190/29866665-a4fde942-8dab-11e7-8e3e-ab6f71ffa999.png)    
6.进入src目录中，运行  
```
> sudo make install
```  
![image](https://user-images.githubusercontent.com/19883190/29866776-034be18e-8dac-11e7-9ef6-79cc620cb356.png)  
7.运行  
```
> redis-server &
```
![image](https://user-images.githubusercontent.com/19883190/29868466-99a2758a-8db1-11e7-9f98-1e3ddded78b2.png)  
8.运行以下命令查看Reids进程  
```
> ps -ef | grep redis
```
![image](https://user-images.githubusercontent.com/19883190/29868594-191a6d72-8db2-11e7-8f43-d060dcb1b151.png)  
9.运行以下命令查看Redis是否启动成功  
```
> telnet devsvc01 6379
```  
若成功连接端口即部署成功
***
## Redis自定义配置文件部署
-  由于实际场景的设置，我们的Redis服务不能按照默认配置启动，必须按照自定的规则的配置启动，如端口号、日志、持久化、主从复制模型、哨兵机制等.
-  当然为了便于日后维护我们需要将Redis-4.0.1生成出一个软链接（即所有的配置路径的地方和启动服务的地方都需要使用软链接的路径，而不直接使用Redis-4.0.1的路径），同时需要按照环境区分redis.conf和sentinel.conf文件，所以我们需要按照以下目录结构创建文件夹  
```
> ln -s redis-4.0.1 redis-current
```
![image](https://user-images.githubusercontent.com/19883190/29906933-0c8bb64e-8e4b-11e7-81cd-6fcb0af4400c.png)    
![image](https://user-images.githubusercontent.com/19883190/29906945-26326e9e-8e4b-11e7-9ab8-d0b128e7abc7.png)    
-  完成上述工作之后，需要运行以下命令将Redis-4.0.1目录下的redis.conf和sentinel.conf文件复制至对应的环境目录下的config目录下  
```
> cp redis-4.0.1/redis.conf redis-4.0.1/sentinel.conf redis-develop/config
```

### 自定义配置
1.运行以下命令打开redis.conf文件并键入`i`进入编辑模式  
```
> vim redis-develop/config/redis.conf
```
  -  配置Redis在后台运行默认为false：
```
daemonize yes
```
  -  当redis在后台运行的时候，redis会将pid记录到下面配置的文件中：
```
pidfile [pid file path]
```
  -  修改bind ip到真实Ip地址：  
```
bind devsvc01
```
  -  修改以下配置自定义端口号：  
```
port 6000
```
  -  修改RDB持久化文件目录：  
```
dir /opt/app/redis/redis-develop/data
```
  -  修改以下配置文件开启AOF持久化功能：  
```
appendonly yes
```
  -  修改默认DBIndex数量大小原始配置的是16 - 根据具体的业务场景数量自行配置：
```
databases 256
```
  -  配置Redis使用的最大内存（单位bytes），此项和maxmemory-policy配合使用，maxmemory-policy默认为数据清除策略,为"volatile-lru"：
```
maxmemory [value]
```
  -  配置数据内存达到最大内存时，redis对数据的操作策略：
```
# volatile-lru  ->对"过期集合"中的数据采取LRU(近期最少使用)算法.如果对key使用"expire"指令指定了过期时间,那么此key将会被添加到"过期# 集合"中。将已经过期/LRU的数据优先移除.如果"过期集合"中全部移除仍不能满足内存需求,将OOM.
# allkeys-lru ->对所有的数据,采用LRU算法
# volatile-random ->对"过期集合"中的数据采取"随即选取"算法,并移除选中的K-V,直到"内存足够"为止. 如果如果"过期集合"中全部移除全部移除# 仍不能满足,将OOM
# allkeys-random ->对所有的数据,采取"随机选取"算法,并移除选中的K-V,直到"内存足够"为止
# volatile-ttl ->对"过期集合"中的数据采取TTL算法(最小存活时间),移除即将过期的数据.
# noeviction ->不做任何干扰操作,直接返回OOM异常
maxmemory-policy noeviction
```
  -  修改完毕之后键入**Esc**然后输入`:wq`，回车保存文件.
  -  输入以下命令运行Redis(当前目录位置redis下)启动Redis    
```
> nohup redis-current/src/redis-server redis-develop/config/redis.conf >> redis-develop/logs/service.out &
```
  -  运行以下命令查看Redis启动是否成功  
```
> telnet devsvc01 6000
```
***
### 主从复制模型搭建
  -  redis目录下创建对应环境目录
```
> mkdir redis-develop
> mkdir redis-develop/config
> mkdir redis-develop/logs
> mkdir redis-develop/data
```
  -  我们现在有三台服务器用来搭建**1 master 2 slave**架构的主从复制模型，三台机器的IP地址分别为**devsvc01**/**devsvc02**/**devsvc03**，现在我们需要在**devsvc01**上搭建Master另外两台机器上搭建Slave. 搭建流程如下（确保三台机器上都已经安装了Redis-安装步骤如上述**Redis安装**所述同时需要按照以上创建软链接的方法在三台服务上分别创建redis-4.0.1的软链接）.

1.比如我们需要搭建Redis-develop的主从复制模型，首先我们需要在三台服务器上创建redis-develop的目录结构，如上述Redis自定义单点部署的目录结构, 同时需要将redis.conf，sentinel.conf文件复制至创建出来的redis-develop/config目录下.
2.假设按照端口分布规则我们的redis-develop端口号都需要设置成6000，那么我们需要按照上述自定义修改端口的方法将三台服务器的端口修改成6000，同时需要按照上述持久化目录修改对应服务器的持久化配置文件.
3.因为我们需要有主从复制模型的支持，所以我们需要在devsvc02和devsvc03机器上将redis-develop的redis.conf配置成从服务器，配置方法如下.
```
slaveof devsvc01 6000
```
4.配置完成之后三台服务器以此运行以下命令启动redis. 
  -  首先启动master devsvc01  
```
> nohup redis-current/src/redis-server redis-develop/config/redis.conf >> redis-develop/logs/service.out &
```
  -  依次启动Slave devsvc02 devsvc03  
```
> nohup redis-current/src/redis-server redis-develop/config/redis.conf >> redis-develop/logs/service.out &
```
5.启动成功之后运行以下命令查看主从复制模型是否成功.  
```
> redis-current/src/redis-cli -h devsvc01 -p 6000  
> info replication
``` 
![image](https://user-images.githubusercontent.com/19883190/29962402-bd25694c-8f35-11e7-9b94-498d3b29d01a.png)  
6.出现以上截图信息的时候就表示主从模型搭建成功. 此时只需要在master中set值的时候，两台slave就能查看master set的数据也是同步到Slave中的.
***
### 哨兵Sentinel
-  哨兵配置文件sentinel.conf
-  由于只是主从复制模型不能起到高可用的目的，所以我们需要启动N个监控去监控主从复制模型的运行情况，并实时的调整，防止主从复制模型整体宕机. Redis哨兵就起到这样的作用，配置如下:    
1.修改bind IP地址
```
bind devsvc01
```  
2.修改哨兵进程的端口
```
port 6001
```  
3.配置哨兵监控的master节点信息以及选举规则
``` 
# sentinel monitor <master-name> <ip> <redis-port> <quorum>
Example: sentinel monitor mymaster devsvc01 6000 2
```
4.配置master节点多长时间无响应之后，哨兵认为master节点宕机
```
# sentinel down-after-milliseconds <master-name> <milliseconds>
# Default is 30 seconds.
Example: sentinel down-after-milliseconds mymaster 3000
```
5.配置哨兵事件发生的时候，需要通过邮件、短信等发送通知
```
# sentinel notification-script <master-name> <script-path>
# The script is called with just two arguments: the first is the event type
# and the second the event description.
Example: sentinel notification-script mymaster /opt/app/redis/redis-develop/redis-notify.sh
```
6.配置当主机切换的时候，需要回调脚本执行一些特殊的通知
```
# When the master changed because of a failover a script can be called in
# order to perform application-specific tasks to notify the clients that the
# configuration has changed and the master is at a different address.
#
# The following arguments are passed to the script:
#
# <master-name> <role> <state> <from-ip> <from-port> <to-ip> <to-port>
```
-  上述配置文件配置完成后，返回至redis目录中，执行以下命令启动sentinel监控服务
```
> nohup redis-current/src/redis-sentinel redis-develop/config/sentinel.conf >> redis-develop/logs/sentinel.log &
```










