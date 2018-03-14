# Elasticsearch
>Elasticsearch requires Java 8 or later.

***

##  1. Install And Configurin Elasticsearch.
**1. Go to the base installation directory.**
```
cd /opt/app
```
**2. Downloaded the .tar.gz package for Elasticsearch v5.5.2.**
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.5.2.tar.gz
```
**3. Compare the SHA produced by sha1sum with the [published SHA](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.0.zip.sha1)**.
```
sha1sum elasticsearch-5.5.2.tar.gz
```
**4. Extract the tar package.**
```
tar -zxvf elasticsearch-5.5.2.tar.gz
```
**5. Go to the Elasticsearch directory($ES_HOME).** 
```
cd ./elasticsearch-5.5.2/
```
**6.  Copy the default two configuration files.**
```
cp ./config/elasticsearch.yml ./config/elasticsearch.yml.copy
cp ./config/log4j2.properties ./config/log4j2.properties.copy
```
**7.  Edit elasticsearch.yml.**
```
vi ./config/elasticsearch.yml
```
__Add the following:__
```
cluster.name: next_dev 
node.name: ${HOSTNAME} 
node.master: true    # master 配置为 true，slave 配置为 false
node.data: true 
path.data: ./data
path.logs: ./log
http.port: 6200      #	修改默认端口号
discovery.zen.ping.unicast.hosts: ["devsvc01", "devsvc02","devsvc03"]
discovery.zen.minimum_master_nodes: 2 # 最少的主节点个数，为了防止脑裂，最好设置为(总结点数/2 + 1)个
network.host: devsvc01  # 这里配置主机ip地址或别名
```
[Check Elasticsearch documentation on this parameter.](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-http.html#modules-http)  
**8. Try start Elasticsearch.**
```
./bin/elasticsearch
```
There could has tow error:
> > [2017-09-07T09:17:40,220][INFO ][o.e.b.BootstrapChecks    ] [devsvc01] bound or publishing to a non-loopback or non-link-local address, enforcing bootstrap checks
ERROR: [2] bootstrap checks failed  
[1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]  
[2]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]  
> > 
Resolve [1]:  
```
sudo su
ulimit -n 65536
```
Edit /etc/security/limits.conf,add or edit：
```
 *        hard    nofile           65536   
 *        soft    nofile           65536
```
```
su dev 
```  
Resolve [2]:
```
sudo sysctl -w vm.max_map_count=262144
```
Configure the elasticsearch.yml but can not access,It's maybe firewall:
just for centos 7 or above
```
systemctl stop firewalld.service
```
**9. Create Link files.**  
```
cd /opt/app/elasticsearch-5.5.2
ln -s /opt/app/elasticsearch-5.5.2/ elasticsearch
```
**10. Start Elasticsearch.**
* Create elasticsearch.sh
```
vi elasticsearch.sh
```
Add the following:
```
#!/bin/bash
# ElasticSearch start or stop script.
pidPath="/opt/app/elasticsearch/pid"
if [ $1 == "start" ];then
arg=$(jps | grep Elasticsearch | awk '{print $1}')
if [ ! $arg ];then
echo "[Info] Executing start command."
cd /opt/app/elasticsearch/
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
start ElasticSearch
```
./elasticsearch.sh start
```
stop ElasticSearch
```
./elasticsearch.sh stop
```
**11. Test [http://devsvc01:6200](http://devsvc01:6200).**
```  
curl -GET http://devsvc01:6200
```
**12. Elasticsearch Cluster Configurin.** 
配置 node1，node2 为 master node.
node2 elasticsearch.yml :
```
cluster.name: next_dev
node.name: ${HOSTNAME}
node.master: true    # master 配置为 true，slave 配置为 false
node.data: true
path.data: ./data
path.logs: ./log
http.port: 6200      #	修改默认端口号
discovery.zen.ping.unicast.hosts: ["devsvc01", "devsvc02","devsvc03"]
discovery.zen.minimum_master_nodes: 2
network.host: devsvc02  # 这里配置主机ip地址或别名
```
node3 elasticsearch.yml :
```
cluster.name: next_dev
node.name: ${HOSTNAME}
node.master: false    # master 配置为 true，slave 配置为 false
node.data: true
path.data: ./data
path.logs: ./log
http.port: 6200      #	修改默认端口号
discovery.zen.ping.unicast.hosts: ["devsvc01", "devsvc02","devsvc03"]
discovery.zen.minimum_master_nodes: 2
network.host: devsvc03  # 这里配置主机ip地址或别名
```
***

##  2. Install Node.js.
1. Install build tools(Optional). 
```
sudo yum install gcc-c++ make
```
2. Go to the base installation directory.  
```
cd /opt/app
```
3. Fetch Node.js packages.  
```
curl -sL https://rpm.nodesource.com/setup_8.x | sudo -E bash -
```
4. Install Node.js and Npm.  
```
sudo yum -y install nodejs npm
```
5. Check it has be install.
```
node -v
npm -v
```
##  3. Install git.  
说明：以下有两种方式安装 git ，推荐使用 yum 直接安装，安装版本默认为1.7.1，如需要最新版的话则选择方式二。
###  方式一：
```
cd /opt/app
sudo yum install git
```
###  方式二：
1. Uninstall git.  
```
cd /opt/app
sudo yum remove git
```
2. Downloaded the .tar.gz package for git. 
```
wget https://github.com/git/git/archive/v2.14.1.tar.gz
```
3. Extract the tar package.
```
tar zxvf v2.14.1.tar.gz
```
4. Go to the git directory($GIT_HOME).  
```
cd git-2.14.1/
```
5. 编译安装.
```
make configure
./configure --prefix=/usr/local/git --with-iconv=/usr/local/libiconv
make all doc
sudo make install install-doc install-html
```
Optional[1], 解决 `make configure` 可能出错:
```
sudo yum install install autoconf automake libtool
sudo yum -y install autoconf
``` 
Optional[2], 解决 `make all doc` 可能出错:
```
sudo yum -y install zlib （系统默认已经装上）
sudo yum -y install zlib-devel
sudo yum -y install perl-ExtUtils-MakeMaker package
sudo yum install asciidoc
sudo yum -y install xmlto
sudo yum install -y openjade  texinfo  perl-XML-SAX
```
6. 修改环境变量.
```
sudo vim /etc/profile
```
Add the following:
```
# git home
export PATH=/usr/local/git/bin:$PATH
```
使其立即生效.
```
source /etc/profile
```
7. 查看是否安装成功.
```
git --version
````
##  3. Install elasticsearch-head.  
1. Go to the base installation directory.  
```
cd /opt/app
```
2. Clone source code.
```
git clone git://github.com/mobz/elasticsearch-head.git
```
3. Modify elasticsearch.yml.
```
vi /opt/app/
```
Add the following:
```
http.cors.enabled: true 			#you must enable CORS in elasticsearch otherwise your browser will rejects requests which appear insecure.
http.cors.allow-origin: "*"			#you must also set http.cors.allow-origin because no origin allowed by default. 
									#http.cors.allow-origin: "*" is valid value, however it’s considered as a security risk as your cluster is open to cross origin from anywhere.
```
4. Running with built in server (推荐方式二启动).
```
cd elasticsearch-head
npm install
```
启动1：
```
npm run start
```
启动2：
```
cd elasticsearch-head
sudo npm install -g grunt
grunt -version
vi _site/app.js
```
```
# 修改 『http://localhost:9200』字段到本机ES端口与IP 例如devsvc01:6200
```
```
nohup grunt server >out.log 2>&1 &
```
启动3：
```
nohup npm run start >out.log 2>&1 &
```
这是在后台运行，并且标准输出以及标准错误全部写入到out.log文件（http://blog.csdn.net/tswisdom/article/details/8548710）  
5. 打开 http://devsvc01:9100/  
##  4. Install bigdesk.  
1. Go to the base installation directory.  
```
cd /opt/app
```
2. Clone source code.
```
git clone https://github.com/hlstudio/bigdesk
```
3. Start bigdesk.
```
cd bigdesk/_site/
nohup python -m SimpleHTTPServer >out.log 2>&1 &
```
4. 打开 http://devsvc01:8000/bigdesk/_site/#nodes/  
进入后注意修改ES node REST endpoint 为 http://devsvc01:6200 
##  5. Install kibana. 
1. Go to the base installation directory.  
```
cd /opt/app
```
2. Downloaded the .tar.gz package for kibana v5.5.2.  
```
wget https://artifacts.elastic.co/downloads/kibana/kibana-5.5.2-linux-x86_64.tar.gz
```
3. Compare the SHA produced by sha1sum with the [published SHA](https://artifacts.elastic.co/downloads/kibana/kibana-5.5.2-linux-x86_64.tar.gz.sha1).
```
sha1sum kibana-5.5.2-linux-x86_64.tar.gz
```
4. Extract the tar package.  
```
tar -zxvf kibana-5.5.2-linux-x86_64.tar.gz
```
5. Go to the Elasticsearch directory($KIBANA_HOME).  
```
cd kibana-5.5.2-linux-x86_64/
```
6.  Copy the default one configuration files. 
```
cp ./config/kibana.yml ./config/kibana.yml.copy
```
7.  Edit kibana.yml.  
```
vi ./config/kibana.yml
```
__Add the following:__
```
server.port: 5601
server.host: "devsvc01"
elasticsearch.url: "http://devsvc01:6200"
```
8. Start kibana
```
nohup ./bin/kibana >out.log 2>&1 &
```
9. open [http://devsvc01:5601/](http://devsvc01:5601/) 
 
##  6. Install X-Pack.  
**1. Go to the elasticsearch installation directory. ** 
```
cd /opt/app/elasticsearch-5.5.2
```
**2. Install X-Pack into Elasticsearch.**
```
bin/elasticsearch-plugin install x-pack
```
**3. Start Elasticsearch.**
```
/opt/app/elasticsearch-5.5.2/bin/elasticsearch
```
**4. Install X-Pack into Kibana.**
```
cd /opt/app/kibana-5.5.2-linux-x86_64
bin/kibana-plugin install x-pack
```
**5. Start Kibana.**
```
nohup ./bin/kibana >out.log 2>&1 &
```
**6. open [http://devsvc01:5601/](http://devsvc01:5601/)**  
default user name : elastic  
default password : changeme  

##  Notes.
1. [xpack-uninstalling/xpack-upgrading](https://www.elastic.co/guide/en/x-pack/5.6/installing-xpack.html#xpack-upgrading)   
2. chnage password.    
* 注意：password 对应的值为新密码。
```
curl -XPUT -u elastic '192.168.0.201:6200/_xpack/security/user/elastic/_password' -d '{
"password" : "changeme"
}'   
```   
* 然后，输入旧密码
```
Enter host password for user 'elastic':
{}
```
 ## License expired
1. 获取 license  
注册申请一个license:  
https://register.elastic.co/marvel_register  
注册后的license会以邮箱的形式进行反馈：  
2. 更新 License  
```
curl -XPUT -u elastic 'http://192.168.0.201:6200/_xpack/license?acknowledge=true' -H "Content-Type: application/json" -d @license.json
```
3. 获取 License 信息  
```
curl -XGET -u elastic:changeme '192.168.0.201:6200/_license'
```
  ## elasticsearch 与 kibana 的自启动
```
sudo vi /etc/rc.local
```
新增如下内容：
```
# start elasticsearch
/opt/app/elasticsearch/elasticsearch.sh start
# start kibana
nohup /opt/app/kibana-5.5.2-linux-x86_64/bin/kibana >out.log 2>&1 &
```