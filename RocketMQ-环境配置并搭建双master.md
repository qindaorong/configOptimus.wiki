## RocketMQ 环境要求
1. java运行环境，maven编译环境。

2. RocketMQ 版本，使用最新的4.2.0 版本。jdk版本要求1.8 + , 内存要求8G+

3. 配置RocketMQ 环境变量
   - `vim /etc/profile`
   - 添加一下环境变量
      ``` 
      #ROCKETMQ_HOME
      ROCKETMQ_HOME=/opt/app/rocketmq
      PATH=$PATH:$ROCKETMQ_HOME/bin
      export ROCKETMQ_HOME PATH
      ```
   - `source /etc/profile`
  
## RocketMQ 模式介绍

1. ### 多Master模式（2m-noslave）

一个集群无Slave，全是Master，例如2个Master或者3个Master

* 优点：配置简单，单个Master宕机或重启维护对应用无影响，在磁盘配置为RAID10时，即使机器宕机不可恢复情况下，由于RAID10磁盘非常可靠，消息也不会丢（异步刷盘丢失少量消息，同步刷盘一条不丢）。性能最高。

* 缺点：单台机器宕机期间，这台机器上未被消费的消息在机器恢复之前不可订阅，消息实时性会受到受到影响。

2. ### 多Master多Slave模式，异步复制（2m-2s-async）

每个Master配置一个Slave，有多对Master-Slave，HA采用异步复制方式，主备有短暂消息延迟，毫秒级。

* 优点：即使磁盘损坏，消息丢失的非常少，且消息实时性不会受影响，因为Master宕机后，消费者仍然可以从Slave消费，此过程对应用透明。不需要人工干预。性能同多Master模式几乎一样。

* 缺点：Master宕机，磁盘损坏情况，会丢失少量消息。

3. ### 多Master多Slave模式，同步双写（2m-noslave）

每个Master配置一个Slave，有多对Master-Slave，HA采用同步双写方式，主备都写成功，向应用返回成功。

* 优点：数据与服务都无单点，Master宕机情况下，消息无延迟，服务可用性与数据可用性都非常高

* 缺点：性能比异步复制模式略低，大约低10%左右，发送单个消息的RT会略高。目前主宕机后，备机不能自动切换为主机，后续会支持自动切换功能。

## RocketMQ 双master环境架构图

 -   双master环境架构图

 - ![image](https://user-images.githubusercontent.com/28891263/39105999-864ebc0c-46eb-11e8-801a-c1c13ff67ac0.png)


## RocketMQ 基础概念明细
1. Name Server是一个几乎无状态节点,可集群部署,节点之间无任何信息同步

2. Broker分为Master与Slave,一个 Master 可以对应多个Slave,但是一个 Slave 只能对应一个 Master,Master与Slave的对应关系通过指定相同的BrokerName,不同的BrokerId来定义,BrokerId 为 0 表示 Master,非 0 表示 Slave。Master 也可以部署多个。每个 Broker 与 Name Server 集群中的所有节点建立长连接,定时注册Topic信息到所有Name Server


## RocketMQ 网络部署特点
* Name Server是一个几乎无状态节点，可集群部署，节点之间无任何信息同步。

* Broker部署相对复杂，Broker 分为Master与Slave，一个Master 可以对应多个Slave，但是一个Slave只能对应一个Master，Master与Slave 的对应关系通过指定相同的BrokerName，不同的BrokerId来定 义，BrokerId为0 表示Master，非0 表示Slave。Master也可以部署多个。每个 Broker与 Name Server集群中的所有节点建立长连接，定时注册 Topic信息到所有 Name Server。

* Producer与Name Server集群中的其中一个节点（随机选择）建立长连接，定期从Name Server取Topic 路由信息，并向提供Topic服务的Master 建立长连接，且定时向Master发送心跳。Producer完全无 状态，可集群部署。

* Consumer与Name Server集群中的其中一个节点（随机选择）建立长连接，定期从Name Server 取Topic路由信息，并向提供Topic服务的Master、Slave建立长连接，且定时向Master、Slave发送心跳。Consumer既可以从Master订阅消息，也可以从Slave订阅消息，订阅规则由Broker 配置决定。

## RocketMQ 部署步骤
1. 下载rocketmq-all-4.2.0-bin-release.zip登录rocketetMQ官网，并下载。

2. 在dev04和dev05环境上新建目录/opt/app/rocketmq，并将rocketmq-all-4.2.0-bin-release.zip移动至目录下。解压zip
      ``` 
      unzip rocketmq-all-4.2.0-bin-release.zip
      ```
3. 新建数据存储和log保存目录

      ``` 
      mkdir /usr/local/rocketmq/store
      mkdir /usr/local/rocketmq/store/commitlog
      mkdir /usr/local/rocketmq/store/consumequeue
      mkdir /usr/local/rocketmq/store/index
      mkdir /usr/local/rocketmq/store/abort
      mkdir /usr/local/rocketmq/store/checkpoint

      mkdir /usr/local/rocketmq/logs
      ```
4. 修改配置文件broker-a.properties,broker-b.properties修改brokerName，其他不变


```
#所属集群名字
brokerClusterName=rocketmq-cluster
#broker名字，注意此处不同的配置文件填写的不一样
brokerName=broker-a
#0 表示 Master，>0 表示 Slave
brokerId=0
#nameServer地址，分号分割
namesrvAddr=rocketmq-nameserver-1:9876;rocketmq-nameserver-2:9876
#在发送消息时，自动创建服务器不存在的topic，默认创建的队列数
defaultTopicQueueNums=4
#是否允许 Broker 自动创建Topic，建议线下开启，线上关闭
autoCreateTopicEnable=true
#是否允许 Broker 自动创建订阅组，建议线下开启，线上关闭
autoCreateSubscriptionGroup=true
#Broker 对外服务的监听端口
listenPort=10911
#删除文件时间点，默认凌晨 4点
deleteWhen=04
#文件保留时间，默认 48 小时
fileReservedTime=120
#commitLog每个文件的大小默认1G
mapedFileSizeCommitLog=1073741824
#ConsumeQueue每个文件默认存30W条，根据业务情况调整
mapedFileSizeConsumeQueue=300000
#destroyMapedFileIntervalForcibly=120000
#redeleteHangedFileInterval=120000
#检测物理文件磁盘空间
diskMaxUsedSpaceRatio=88
#存储路径
storePathRootDir=/opt/app/rocketmq/store
#commitLog 存储路径
storePathCommitLog=/opt/app/rocketmq/store/commitlog
#消费队列存储路径存储路径
storePathConsumeQueue=/opt/app/rocketmq/store/consumequeue
#消息索引存储路径
storePathIndex=/opt/app/rocketmq/store/index
#checkpoint 文件存储路径
storeCheckpoint=/opt/app/rocketmq/store/checkpoint
#abort 文件存储路径
abortFile=/opt/app/rocketmq/store/abort
#限制的消息大小
maxMessageSize=65536
#flushCommitLogLeastPages=4
#flushConsumeQueueLeastPages=2
#flushCommitLogThoroughInterval=10000
#flushConsumeQueueThoroughInterval=60000
#Broker 的角色
#- ASYNC_MASTER 异步复制Master
#- SYNC_MASTER 同步双写Master
#- SLAVE
brokerRole=ASYNC_MASTER
#刷盘方式
#- ASYNC_FLUSH 异步刷盘
#- SYNC_FLUSH 同步刷盘
flushDiskType=ASYNC_FLUSH
#checkTransactionMessageEnable=false
#发消息线程池数量
#sendMessageThreadPoolNums=128
#拉消息线程池数量
#pullMessageThreadPoolNums=128

```

5. 修改项目xml.cd 到/opt/app/rocketmq/conf 目录下执行语句

```
cd /opt/app/rocketmq && sed -i 's#${user.home}#/opt/app/rocketmq#g' *.xml
```


6. 修改执行环境配置，cd 到/opt/app/rocketmq/bin目录下修改runbroker.sh

```
#===========================================================================================
# 开发环境配置 JVM Configuration
#===========================================================================================
JAVA_OPT="${JAVA_OPT} -server -Xms1g -Xmx1g -Xmn512m"
```

7. 修改执行环境配置，cd 到/opt/app/rocketmq/bin目录下修改runserver.sh
```
#===========================================================================================
# 开发环境配置 JVM Configuration
#===========================================================================================
JAVA_OPT="${JAVA_OPT} -server -Xms1g -Xmx1g -Xmn512m -XX:MetaspaceSize=128m -XX:MaxMetaspaceSize=320m"
```

8.启动NameServer (master1、master2),cd 到/opt/app/rocketmq/bin目录下，分别执行
```

nohup sh mqnamesrv &
nohup sh mqbroker -c /opt/app/rocketmq/conf/2m-noslave/broker-a.properties >/dev/null 2>&1 &

```


9.搭建RocketMQ Console 
下载git clone https://github.com/apache/rocketmq-externals

```
#在rocketmq-externals 目录下编译工程
mvn clean package -Dmaven.test.skip=true

```

10.修改配置文件application.properties
修改rocketmq.config.namesrvAddr属性，指向集群地址

```
server.port=8080 
rocketmq.config.namesrvAddr=192.168.0.204:9876;192.168.0.205:9876
rocketmq.config.isVIPChannel=false

```

