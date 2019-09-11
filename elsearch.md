# 下载ElasticSearch6.2.4
> ElasticSearch是一个基于Lucene的搜索服务器。它提供了一个分布式多用户能力的全文搜索引擎，基于RESTful web接口。Elasticsearch是用Java语言开发的，并作为Apache许可条款下的开放源码发布，是一种流行的企业级搜索引擎。ElasticSearch用于云计算中，能够达到实时搜索，稳定，可靠，快速，安装使用方便。官方客户端在Java、.NET（C#）、PHP、Python、Apache Groovy、Ruby和许多其他语言中都是可用的。根据DB-Engines的排名显示，Elasticsearch是最受欢迎的企业搜索引擎，其次是Apache Solr，也是基于Lucene。    —— [百度百科](https://baike.baidu.com/item/elasticsearch/3411206?fr=aladdin)

https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.2.4.tar.gz

# 安装并启动ElasticSearch
- **jdk安装** ：请自行卸载open-jdk，并安装jdk；
- **版本** ：jdk1.8+；

## 解压文件 将文件下载到自己创建到目录
* 安装路径

``` linux
/opt/app/es/elsearch tar -zxvf elasticsearch-6.2.4.tar.gz
```

* 创建data和log目录

``` linux
cd /opt/app/es
mkdir data,logs
```

* 创建elasticsearch用户，root用户启动elasticsearch会失败

``` linux
groupadd elsearch//添加分组
useradd elsearch -g elsearch //添加用户并添加到elsearch组中
chown -R elsearch:elsearch /opt/app/es/elasticsearch-6.3.2/ //给文件赋权限 
```

* 修改配置文件elasticsearch.yml
``` yml
# ----------------------------------- Paths ------------------------------------
#
# Path to directory where to store the data (separate multiple locations by comma):
#
path.data: /opt/app/es/data
#
#Path to log files:
#
path.logs: /opt/app/es/logs
#
# ----------------------------------- Memory -----------------------------------
#
# Lock the memory on startup:
#
bootstrap.memory_lock: false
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
#
# For more information, consult the network module documentation.
#
# --------------------------------- Discovery ----------------------------------
```

* 启动并查看，需要使用非root用户启动
``` linux
su elsearch //切换用户为elsearch
cd /opt/app/es/elasticsearch-6.2.4/bin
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
