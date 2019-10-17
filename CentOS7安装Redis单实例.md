由于环境差异，安装过程可能遇到各种各样的问题，不要慌，根据错误提示解决即可。
### 下载redis

下载地址在：redis.io

比如把Redis安装到/usr/local/soft/

```linux
cd /usr/local/soft/
wget http://download.redis.io/releases/redis-5.0.5.tar.gz
```

### 解压压缩包
```linux
tar -zxvf redis-5.0.5.tar.gz
```

### 安装gcc依赖
Redis是C语言编写的，编译需要
```linux
yum install gcc
```

### 编译安装
```linux
cd redis-5.0.5
make MALLOC=libc
```
将/usr/local/redis-5.0.5/src目录下二进制文件安装到/usr/local/bin

```linux
cd src
make install
```

### 修改配置文件
默认的配置文件是/usr/local/redis-5.0.5/redis.conf
后台启动
```linux
daemonize no
```
改成

```linux
daemonize yes
```

下面一行必须改成 bind 0.0.0.0 或注释，否则只能在本机访问

```linux
bind 127.0.0.1 
```

如果需要密码访问，取消requirepass的注释

```linux
requirepass #yourpassword
```

### 使用指定配置文件启动Redis（这个命令建议配置alias）

```linux
/usr/local/soft/redis-5.0.5/src/redis-server /usr/local/soft/redis-5.0.5/redis.conf
```

### 进入客户端（这个命令建议配置alias）
/usr/local/soft/redis-5.0.5/src/redis-cli

### 停止redis（在客户端中）
```linux
redis> shutdown
```
或者

```linux
ps -aux | grep redis
kill -9 xxxx
```
### Redis可视化客户端
链接：https://pan.baidu.com/s/1m6QoUaU0AKLfiXGhSNDJww
提取码：ewa0