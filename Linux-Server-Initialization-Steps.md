### Create user group and user
```
sudo groupadd next
sudo useradd -s /bin/bash -g next dev
﻿sudo passwd dev
```
### Add user to sudoers without password
- Add permission and start editing
```
sudo chmod u+wx /etc/sudoers
sudo vim /etc/sudoers
```
- Switch to line 92 and add user below root **
```
root    ALL=(ALL)       ALL
dev     ALL=(ALL)       NOPASSWD:ALL
```
### Enable password login
- Start editing
```
sudo vim /etc/ssh/sshd_config
```
- Switch to line 82 and change no to **yes**
```
PasswordAuthentication yes
```
- Restart sshd
```
sudo /etc/init.d/sshd restart
```
### Change /etc/hosts and add all server to this file
- Add permisssion and start editing
```
sudo chmod o+x /etc/hosts
sudo vim /etc/hosts
```
- Paste ip hosts mapping, such as :
```
192.168.0.201 devsvc01
192.168.0.202 devsvc02
192.168.0.203 devsvc03
```
### Create /opt/app folder and graint permissions
```
cd /opt
sudo mkdir app
sudo chown dev:next app
```
### Set hostname and relogin
```
sudo hostname xxx
```
### Set show line number for VIM
```
sudo vim /etc/vimrc
```
### Go to the end of file, and add
```
set nu
```