## 代理windowserver服务器准备（dev环境使用192.168.0.200服务器）
* 从网上下载CCProxy并安装完毕
* 在windowserver服务器上配置vpn设置，具体请参考[vpn配置说明](https://github.com/NextDeveloperTeam/NextMIS/wiki/IKEV2%E8%AF%81%E4%B9%A6%E5%AF%BC%E5%85%A5%E5%8F%8AVPN%E8%BF%9E%E6%8E%A5%E9%85%8D%E7%BD%AE%E6%89%8B%E5%86%8C)
* 打开服务器网络共享开关
   - 控制面板\网络和 Internet\网络和共享中心\高级共享设置，勾选"启用文件和打印机共享"即可
   - 在vm 服务器上使用ping命令测试，是否可以连通
* 开启CCProxy，并配置访问用户相关信息
   - ![image](https://user-images.githubusercontent.com/28891263/40096485-a83f16de-5903-11e8-9dc9-b59673cd5ee7.png)
   - 用户名：dev 密码：111111
   - ![image](https://user-images.githubusercontent.com/28891263/40096513-cd848ef6-5903-11e8-98cf-7635327fd092.png)
   - 配置多台需要连接的服务器
   - ![image](https://user-images.githubusercontent.com/28891263/40096554-ef0e2d48-5903-11e8-86fe-3f8c7b907695.png)
   - CCProxy 代理服务器设置（prot可以修改）


## vm 服务器相关配置（举例devsvc01）
   - 修改profile文件，使用命令 sudo vim /etc/profile 
   - 在文件中添加一下内容
     ```
     http_proxy=http://dev:111111@192.168.0.200:8089
     ftp_proxy=http://dev:111111@192.168.0.200:8089
     export http_proxy
     export ftp_proxy
     ```
   - 使用 source /etc/profile ，使修改生效。
   - 测试使用 wget www.google.com  
     - 查看是否可以接收到网页。如果可以说明配置成功

     
