# 下载ElasticSearch7.4.2 
> ElasticSearch是一个基于Lucene的搜索服务器。它提供了一个分布式多用户能力的全文搜索引擎，基于RESTful web接口。Elasticsearch是用Java语言开发的，并作为Apache许可条款下的开放源码发布，是一种流行的企业级搜索引擎。ElasticSearch用于云计算中，能够达到实时搜索，稳定，可靠，快速，安装使用方便。官方客户端在Java、.NET（C#）、PHP、Python、Apache Groovy、Ruby和许多其他语言中都是可用的。根据DB-Engines的排名显示，Elasticsearch是最受欢迎的企业搜索引擎，其次是Apache Solr，也是基于Lucene。    —— [百度百科](https://baike.baidu.com/item/elasticsearch/3411206?fr=aladdin)

https://www.elastic.co/cn/downloads/

# 安装并启动ElasticSearch
- **jdk安装** ：请自行卸载open-jdk，并安装jdk；
- **版本** ：jdk1.8+；

## 解压文件 将文件下载到自己创建到目录
* 安装路径

``` linux
/opt/app/elasticsearch-7.4.2 
```
``` linux
tar -zxvf elasticsearch-7.4.2-linux-x86_64.tar.gz
```


* 在elasticsearch-7.4.2下创建data以及data/data和data/logs目录

``` linux
cd /opt/app/elasticsearch-7.4.2
mkdir data
mkdir data logs
```

* 创建elasticsearch用户，root用户启动elasticsearch会失败

``` linux
groupadd elsearch//添加分组
useradd elsearch -g elsearch //添加用户并添加到elsearch组中
chown -R elsearch:elsearch /opt/app/elasticsearch-7.4.2/ //给文件赋权限 
```

* 修改主节点配置文件elasticsearch.yml
``` yml
# ======================== Elasticsearch Configuration =========================
#
# NOTE: Elasticsearch comes with reasonable defaults for most settings.
#       Before you set out to tweak and tune the configuration, make sure you
#       understand what are you trying to accomplish and the consequences.
#
# The primary way of configuring a node is via this file. This template lists
# the most important settings you may want to configure for a production cluster.
#
# Please consult the documentation for further information on configuration options:
# https://www.elastic.co/guide/en/elasticsearch/reference/index.html
#
# ---------------------------------- Cluster -----------------------------------
#
# Use a descriptive name for your cluster:
#
cluster.name: galaxy-application
#
# ------------------------------------ Node ------------------------------------
#
# Use a descriptive name for the node:
#
node.name: node-master
#
# Add custom attributes to the node:
#
#node.attr.rack: r1
#
# ----------------------------------- Paths ------------------------------------
#
# Path to directory where to store the data (separate multiple locations by comma):
#
path.data: /opt/app/elasticsearch-7.4.2/data/data
#
# Path to log files:
#
path.logs: /opt/app/elasticsearch-7.4.2/data/logs
#
# ----------------------------------- Memory -----------------------------------
#
# Lock the memory on startup:
#
#bootstrap.memory_lock: true
#
# Make sure that the heap size is set to about half the memory available
# on the system and that the owner of the process is allowed to use this
# limit.
#
# Elasticsearch performs poorly when the system is swapping the memory.
#
# ---------------------------------- Network -----------------------------------
#
# Set the bind address to a specific IP (IPv4 or IPv6):
#
network.host: 0.0.0.0
#
# Set a custom port for HTTP:
#
http.port: 9200
http.cors.enabled: true
http.cors.allow-origin: "*"
#
# For more information, consult the network module documentation.
#
# --------------------------------- Discovery ----------------------------------
#
# Pass an initial list of hosts to perform discovery when this node is started:
# The default list of hosts is ["127.0.0.1", "[::1]"]
#
#discovery.seed_hosts: ["host1", "host2"]
#
# Bootstrap the cluster using an initial set of master-eligible nodes:
#
cluster.initial_master_nodes: ["node-master"]
#
# For more information, consult the discovery and cluster formation module documentation.
#
# ---------------------------------- Gateway -----------------------------------
#
# Block initial recovery after a full cluster restart until N nodes are started:
#
#gateway.recover_after_nodes: 3
#
# For more information, consult the gateway module documentation.
#
# ---------------------------------- Various -----------------------------------
#
# Require explicit names when deleting indices:
#
#action.destructive_requires_name: true

```
* 安装openjdk-11,因为elasticsearch-7.4.2默认使用的jdk版本最低支持jdk11
在/opt/app下解压openjdk-11.0.1_linux-x64_bin.tar.gz
``` linux
tar -zxvf openjdk-11.0.1_linux-x64_bin.tar.gz
```

* 修改从节点配置文件elasticsearch.yml

```yml
# ======================== Elasticsearch Configuration =========================
#
# NOTE: Elasticsearch comes with reasonable defaults for most settings.
#       Before you set out to tweak and tune the configuration, make sure you
#       understand what are you trying to accomplish and the consequences.
#
# The primary way of configuring a node is via this file. This template lists
# the most important settings you may want to configure for a production cluster.
#
# Please consult the documentation for further information on configuration options:
# https://www.elastic.co/guide/en/elasticsearch/reference/index.html
#
# ---------------------------------- Cluster -----------------------------------
#
# Use a descriptive name for your cluster:
#
cluster.name: galaxy-application
#
# ------------------------------------ Node ------------------------------------
#
# Use a descriptive name for the node:
#
node.name: node-17
#
# Add custom attributes to the node:
#
#node.attr.rack: r1
#
# ----------------------------------- Paths ------------------------------------
#
# Path to directory where to store the data (separate multiple locations by comma):
#
path.data: /opt/app/elasticsearch-7.4.2/data/data
#
# Path to log files:
#
path.logs: /opt/app/elasticsearch-7.4.2/data/logs
#
# ----------------------------------- Memory -----------------------------------
#
# Lock the memory on startup:
#
#bootstrap.memory_lock: true
#
# Make sure that the heap size is set to about half the memory available
# on the system and that the owner of the process is allowed to use this
# limit.
#
# Elasticsearch performs poorly when the system is swapping the memory.
#
# ---------------------------------- Network -----------------------------------
#
# Set the bind address to a specific IP (IPv4 or IPv6):
#
network.host: 0.0.0.0
#
# Set a custom port for HTTP:
#
http.port: 9200
http.cors.enabled: true
http.cors.allow-origin: "*"
#
# For more information, consult the network module documentation.
#
# --------------------------------- Discovery ----------------------------------
#
# Pass an initial list of hosts to perform discovery when this node is started:
# The default list of hosts is ["127.0.0.1", "[::1]"]
#
discovery.seed_hosts: ["192.168.100.16", "192.168.100.17","192.168.100.18"]
#
# Bootstrap the cluster using an initial set of master-eligible nodes:
#
cluster.initial_master_nodes: ["node-master"]
#
# For more information, consult the discovery and cluster formation module documentation.
#
# ---------------------------------- Gateway -----------------------------------
#
# Block initial recovery after a full cluster restart until N nodes are started:
#
#gateway.recover_after_nodes: 3
#
# For more information, consult the gateway module documentation.
#
# ---------------------------------- Various -----------------------------------
#
# Require explicit names when deleting indices:
#
#action.destructive_requires_name: true

```


修改jvm.options
1. 内存大小

``` linux
-Xms1g
-Xmx1g
```
修改为

``` linux
-Xms512m #根据机器内存大小
-Xmx512m #根据机器内存大小
```
2.修改默认GC算法
``` linux
## GC configuration
##-XX:+UseConcMarkSweepGC #原始
-XX:+UseG1GC       #修改后使用G1
-XX:CMSInitiatingOccupancyFraction=75
-XX:+UseCMSInitiatingOccupancyOnly
```
3.修改bin目录下elasticsearch

在source "`dirname "$0"`"/elasticsearch-env前添加自己刚才解压的openjdk11

``` linux
#配置自己的jdk11
export JAVA_HOME=/opt/app/jdk-11.0.1
export PATH=$JAVA_HOME/bin:$PATH
```




* 启动并查看，需要使用非root用户启动
``` linux
su elsearch //切换用户为elsearch
cd /opt/app/elasticsearch-7.4.2/bin
./elasticsearch -d
```
* 查看是否启动成功
``` linux
curl http://自己配置的IP地址:9200/ 
```
# 启动常见问题 ElasticSearch启动报错[bootstrap checks failed]
1. max file descriptors [65535] for elasticsearch process is too low, increase to at least [65536]
>**修改/etc/security/limits.conf追加以下内容**
``` linux
  soft nofile 65536
  hard nofile 65536
```  
此文件修改后需要重新登录用户，才会生效。

2. max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
>**修改/etc/sysctl.conf追加以下内容**
``` linux
vm.max_map_count=655360
``` 
编辑完成后执行
``` linux
sysctl -p
``` 
重启ElasticSearch，成功.


# elsearch启动脚本
```shell
#!/bin/bash
# ElasticSearch start or stop script.
pidPath="/opt/app/elasticsearch-7.4.2/pid"
if [ $1 == "start" ];then
arg=$(jps | grep Elasticsearch | awk '{print $1}')
if [ ! $arg ];then
echo "[Info] Executing start command."
cd /opt/app/elasticsearch-7.4.2/
./bin/elasticsearch -d -p pid
else
echo `jps | grep Elasticsearch`
echo "[Warning] ElasticSearch has started."
fi
elif [ $1 == "stop" ];then
if [ ! -f "$pidPath" ];then
echo "[Warning] Can not find pid about ES.";
jps | grep Elasticsearch | awk '{print $1}' > pid;
#kill 'jps | grep Elasticsearch | awk '{print $1}''
fi
if [ -s pid ];then
echo "[Info] Executintg stop command."
kill `cat pid`
else
echo "[Warning] ElasticSearch dose not start."
fi
else
echo "[Warning] Please make sure the position variable is start or stop."
fi

```