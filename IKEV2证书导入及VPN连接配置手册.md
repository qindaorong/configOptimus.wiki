服务器位置 | IP | 账号 | 密码|证书
:---:|:---:|:---:|:---:|:---:
US | 107.151.161.194 | myUserName | myUserPass | http://52.52.213.224:8001/ca.cert-US.cer
JP | 180.235.138.33 | myUserName | Next@123 | http://52.52.213.224:8001/JPAO.ca.cert.pem

--- 
请下载配置手册：   
* [IKEV2证书导入及VPN连接配置手册.pdf](https://github.com/NextDeveloperTeam/BackendService/files/1902134/IKEV2.VPN.pdf)

# Shadowsocks
## 服务器配置（Osaka, JP）
考虑到部分手机没有支持较新加密方式的客户端，这里就暂时使用旧的加密方式，未开启混淆插件。

配置二维码：

![](https://user-images.githubusercontent.com/35982107/40973709-ceab1da0-68f7-11e8-8c8c-125f2d4fbafd.png)

手动输入：
```
Server Address: 180.235.138.33
Server Port: 444
Password: RYxCoHpHzczYTV
Encryption: chacha20
```
## Windows
1. 下载客户端 https://github.com/shadowsocks/shadowsocks-windows/releases ；然后解压到某个目录，比如 C:\Shadowsocks
2. ~~下载 simple-obfs 混淆插件 https://github.com/shadowsocks/simple-obfs/releases ；然后解压到和上面相同的目录~~
3. 此时，目录下有 ~~三~~ 个并列的文件：Shadowsocks.exe ~~、libwinpthread-1.dll、obfs-local.exe~~
4. 打开 Shadowsocks.exe，根据上面给出的信息填写服务器配置
5. 右键点击任务栏托盘的纸飞机图标，选择开启系统代理；同时可选择开机启动

注意：
* 根据需要，代理模式可选 PAC（根据 gfwlist 规则分流）和全局模式
* 本地 PAC 更新方法：右键点击托盘图标，在 PAC 菜单下面，选择从 GFWList 更新本地 PAC，稍等片刻会有一条推送提示更新成功
* 不使用系统代理的程序，可以配置代理 localhost:1080 使用 Shadowsocks，端口号可在服务器设置里修改

## macOS
1. 下载客户端 https://github.com/shadowsocks/ShadowsocksX-NG/releases ；解压后复制到 /Applications 目录
2. 打开 ShadowsocksX-NG 应用，根据上面给出的信息填写服务器配置，没有混淆插件的设置也不影响使用

注意：
* 代理模式可选 PAC（根据 gfwlist 规则分流）、全局模式和手动模式，其中手动模式不开启系统代理
* 本地 PAC 更新方法：点击菜单栏纸飞机图标，在 PAC 菜单下面，选择从 GFWList 更新 PAC，稍等片刻会有一条推送提示更新成功
* 开机启动、HTTP/SOCKS 代理等设置可在纸飞机图标 -> Preferences 下面找到

## Android
1. 下载客户端：[Google Play](https://play.google.com/store/apps/details?id=com.github.shadowsocks)、[APK](https://github.com/shadowsocks/shadowsocks-android/releases)
2. ~~下载 simple-obfs 混淆插件：[Google Play](https://play.google.com/store/apps/details?id=com.github.shadowsocks.plugin.obfs_local)、[APK](https://github.com/shadowsocks/simple-obfs-android/releases)~~