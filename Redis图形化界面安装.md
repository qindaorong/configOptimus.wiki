## 安装以及运行
-  需要预先下载redis-stat代码上传至linux环境中，然后执行以下命令进行编译以及启动
```
> sudo yum install ruby
> sudo yum install rubygems
> sudo yum -y install gcc ruby-devel
> sudo yum install gcc-c++ libstdc++-devel
> sudo gem install redis-stat
> cd redis-stat/bin
> redis-stat devsvc01:6000 devsvc02:6000 devsvc03:6000 --server=6009 10 --daemon
```