# Linux 环境下 kafka集群搭建


## kafka集群环境搭建基础
> kafka集群依赖JDK环境和ZOOKEEPER环境，所以必须先搭建以上两个环境。


## jdk环境搭建

1. 从官网上下载(http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) jdk1.8
2. 放置在部署机器 /home/dev 目录下
3. 移动压缩包jdk-8u144-linux-x64.tar.gz 至 /opt/app 下
4. 使用命令解压压缩包
  -  `tar -zxvf jdk-8u144-linux-x64.tar.gz`
5. 使用 vim /etc/profile 编辑profile文件
 -  `vim /etc/profile`
 - ![image](https://user-images.githubusercontent.com/28891263/29869959-c83434c8-8db7-11e7-9b2b-5bde155ae34f.png)

6. 运行以下命令，使/etc/profile文件生效
-  `source /etc/profile`

7. 使用 java -version命令，测试安装是否正确。
 - `java -version`

 - ![image](https://user-images.githubusercontent.com/28891263/29870288-58cd08d8-8db9-11e7-8f6b-3c71e0c7a560.png)

## 网络相关配置
1.防火墙设置：
 - 关闭防火墙 

     `systemctl stop firewalld`
 - 打开防火墙 

     `systemctl start firewalld`

 - 禁止firewall开机启动

      `systemctl disable firewalld`

 - 设置firewall开机启动 

     `systemctl enable firewalld`

2. 配置静态IP地址
* 进入/etc/sysconfig/network-scripts目录，找到该接口的配置文件（ifcfg-enp0s3）。修改以下配置项，如果没有请添加。
   ```
BOOTPROTO="static"

IPADDR=192.168.10.128

NETMASK=255.255.255.0

   ```
3. 重启网络服务
   ```
 systemctl restart network.service
   ```

## ZOOKEEPER环境搭建

1. 从官网上下载zookeeper-3.4.10.tar.gz 

2. 将下载好的zookeeper-3.4.10.tar.gz 放置在/home/dev和/opt/app路径下

3. 解压/opt/app路径下的zookeeper-3.4.10.tar.gz 

 - `tar -zxvf zookeeper-3.4.10.tar.gz`

4. 执行下面语句让zk支持集群，首先在/opt/app/zookeeper-3.4.10/conf目录下执行下面操作

 - `cp conf/zoo_sample.cfg conf/zoo.cfg`

5.修改文件内容，指定文件保存路径，并支持集群部署

 - ![image](https://user-images.githubusercontent.com/28891263/29870452-1a889c9e-8dba-11e7-9e7c-bd49c46c6e4d.png)

6.切换到/opt/app/zookeeper-3.4.10/data目录下，新建一个myid的文本文件

 - server.1=这台机器上设置1
 - server.2=这台机器上设置2
 - server.3=这台机器上设置3

7.三台机器切换到zookeeper安装目录的bin下，使用命令依次启动服务器上的zookeeper服务。
 - `./zkServer.sh start`
 - ![image](https://user-images.githubusercontent.com/28891263/29870657-4b12cdde-8dbb-11e7-9d8d-050ee51f52db.png)
 - `./zkServer.sh status`  
 - 出现上述文字说明zookeeper集群搭建成功 

## kafka集群搭建

1. 去官网上下载KAFKA，我们这里用的是kafka_2.11-0.11.0.0.tgz 版本。

2. 将下载好的kafka_2.11-0.11.0.0.tgz 放置在/home/dev和/opt/app路径下

3. 解压/opt/app路径下的kafka_2.11-0.11.0.0.tgz 

   - `tar -zxvf kafka_2.11-0.11.0.0.tgz`

4. 修改server.properties 配置文件

   - `cd /opt/app/kafka_2.11-0.11.0.0/config`

5. 修改配置文件为以下样式

 - ![image](https://user-images.githubusercontent.com/28891263/29903193-25efefe4-8e35-11e7-86f1-b04e053e62fc.png)
 - broker.id 为当前机器对应的节点，三台机器不可以重复！
 - log.dirs 为log日志存放地址
 - auto.create.topics.enable =true 这行很重要，允许创建新的topic 
 - listeners=PLAINTEXT://本机ip:kafka服务端口
 - advertised.listeners=PLAINTEXT://本机ip:kafka服务端口
 - zookeeper.connect=devsvc01:2181,devsvc02:2181,devsvc03:2181 为已经配置好的zookeeper集群

6. 依次启动3台机器的kafka服务
-  进入到kafka的bin目录  

   `cd /opt/app/kafka_2.11-0.11.0.0/bin`
-  启动服务 

  `./kafka-server-start.sh -daemon ../config/server.properties`

7. 检查服务是否启动成功

- 执行命令 jps

-  ![image](https://user-images.githubusercontent.com/28891263/30198278-68992c1e-949f-11e7-8219-f97085c9f98f.png)

- 出现上图，说明启动成功。

8. kafka 服务端口说明

|devsvc01|devsvc02|devsvc03|
| :--: | :--:|   :--:   |
| 6101      |   6102    | 6103   |



## 测试
 启动已经搭建好的springCloud程序，测试是否搭建成功。
 -  ![image](https://user-images.githubusercontent.com/28891263/29903435-742ab1ac-8e36-11e7-9dfb-4a045c4ccf08.png)

 -  依次启动nextTruckingEurekaServer 和 nextTruckingMessageCenter 工程

 -  调用nextTruckingMessageCenter 工程中的向kafka集群发送消息接口，出现一下图片说明发送成功。

 -  ![image](https://user-images.githubusercontent.com/28891263/29903502-c8882018-8e36-11e7-875a-f7ffec948ac1.png)


## 结束语
以上为在nextTrucking 3台刀片机器上搭建kafka集群过程，请大家查看。


