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