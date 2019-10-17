本文基于Redis单实例安装安装。

开启哨兵模式，至少需要3个Sentinel实例（奇数个，否则无法选举Leader）。
### 本例通过3个Sentinel实例监控3个Redis服务（1主2从）。

```linux
IP地址	          节点角色&端口
192.168.8.203	Master：6379 / Sentinel : 26379
192.168.8.204	Slave ：6379 / Sentinel : 26379
192.168.8.205	Slave ：6379 / Sentinel : 26379
```

网络结构图：
![1](https://user-images.githubusercontent.com/28891263/66988107-8aa0ef00-f0f4-11e9-96d8-d3160f53169d.png)

### 在204和205的redis.conf配置中添加一行

```linux
slaveof 192.168.8.203 6379
```

### 在203、204、205创建sentinel配置文件（单例安装后根目录下默认有sentinel.conf，可以先备份默认的配置）

```linux
cd /usr/local/soft/redis-5.0.5
mkdir logs
mkdir rdbs
mkdir sentinel-tmp
vim sentinel.conf
```

### sentinle.conf配置文件内容，三台机器相同
```linux
daemonize yes
port 26379
protected-mode no
dir "/usr/local/soft/redis-5.0.5/sentinel-tmp"
sentinel monitor redis-master 192.168.8.203 6379 2
sentinel down-after-milliseconds redis-master 30000
sentinel failover-timeout redis-master 180000
sentinel parallel-syncs redis-master 1
```

### 在3台机器上分别启动Redis和Sentinel
```linux
cd /usr/local/soft/redis-5.0.5/src
./redis-server ../redis.conf
./redis-sentinel ../sentinel.conf
```


### 在3台机器上查看集群状态：
```linux
redis> info replication
```

![2](https://user-images.githubusercontent.com/28891263/66988303-e10e2d80-f0f4-11e9-8921-7d039dc06757.png)


### 模拟master宕机，在203执行：
```linux
redis> shutdown
```
注意看sentinel.conf里面的redis-master被修改了，变成了当前master的IP端口。
```linux
redis> info replication
```

这个时候会有一个slave节点被Sentinel设置为master。
再次启动master，它不一定会被选举为master。

slave宕机和恢复测试省略。




