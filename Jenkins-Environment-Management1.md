# Jenkins Environment Management

***

##  1. Install Jenkins
.  
.  
.  
## Pre Steps
### x.1 Execute SonarQube Scanner
JDK : JDK8
Analysis properties : 
```
sonar.projectKey=sonar.backendservice
sonar.projectName=Sonar_BackendService
sonar.projectVersion=1.2.16
sonar.sourceEncoding=UTF-8
sonar.modules=java-module,javascript-module
#java module
java-module.sonar.sources=src/main/java
java-module.sonar.language=java
java-module.sonar.projectBaseDir=.
#javascript module
javascript-module.sonar.sources=src/main/webapp/scripts
javascript-module.sonar.language=js
javascript-module.sonar.projectBaseDir=.
```


## Build :  
Root POM ： pom.xml
Goals and options ： clean package -Dmaven.test.skip=true -Dprofiles.active=test



##  x. Publish project over SSH   
### x.1 Install Publish over SSH Plugin    
* Manage Jenkins -> Manage Plugins -> Available -> Filter:"Publish over SSH" -> Install without restart
### x.2 Configure Publish over SSH for Jenkins   
* Manage Jenkins -> Configure System -> Publish over SSH   

* Input :    

Passphrase = password to connect to.  

* SSH Servers    

Name = 192.168.0.204-ssh   
Hostname = 192.168.0.204   
Username = root   
Remote Directory = /	 

### x.3 Configure Publish over SSH for Service         
* BackendService-auto-tes -> Configure -> Build Environment -> select 'Send files or execute commands over SSH after the build runs'   

* Input : 

Name : 192.168.0.204-ssh   

* Transfers  

Source files = target\*.war   
Remove prefix = target   
Remote directory = /opt/app   
Exec command = /opt/app/deploy.sh backendService

* Post-build Actions -> Archive the artifacts   
Files to archive = target\*.war   
* Defined CLASSPATH variables   
```
vim catalina.sh
```
No.147 line add fellow :
```
JAVA_OPTS="$JAVA_OPTS -Dspring.profiles.active=dev,fast,dbchange"
```
* Reset Port    

Server Name | Tomcat Name | Shutdown Port | http Port | https Port | Ajp Port   
:----: | :----: | :----: | :----: | :----: | :----: 
BackendService | tomcat-backendService | 8005 | 8080 | 8443 | 8009
CacheService | tomcat-cacheService | 8006 | 8081 | 8444 | 8010
CrawlerService | tomcat-crawlerService| 8007 | 8082 | 8445 | 8011
EmailService| tomcat-mailService| 8008 | 8083 | 8446 | 8012
* backend_deploy.sh  (replace by deploy.sh)
```
#!/bin/sh

# author : Donald
# date : 2017.12.27
# desc : Deploy Backend Service to tomcat when Jenkins build it success.

tomcat_path=/opt/app/apache-tomcat-8.5.24-backend

project_name=/opt/app/wiztruck-0.0.1-SNAPSHOT.war
echo '[Info]--['$project_name'] Deploying Backend Service...'
if [ -f $project_name  ]; then
        echo '[Info]--['$project_name'] Deploying' $project_name '...'
        # stop tomcat
        echo '[Info]--['$project_name'] Stop tomcat...'
        bash $tomcat_path/bin/catalina.sh stop
        # ensure proccess stop.
        sleep 2
        ps -ef | grep 'tomcat' | grep -v grep | awk '{print $2}' | xargs kill -9
        # delete old ROOT
        echo '[Info]--['$project_name'] Delete old project in webapps...'
        rm -rf $tomcat_path/webapps/ROOT $tomcat_path/webapps/ROOT.war
        echo '[Info]--['$project_name'] Copy war to webapps...'
        cp $project_name $tomcat_path/webapps/ROOT.war
        # backup
        # echo '[Info]--['$project_name'] Backup war...'
        #mv $tomcat_path/webapps/ROOT.war $tomcat_pathbak/ROOT.war.date +%Y%m%d%H%M%S.bak
        # start tomcat
        echo '[Info]--['$project_name'] Statrt tomcat...'
        nohup bash $tomcat_path/bin/catalina.sh start & tailf $tomcat_path/logs/catalina.out
else 
        echo Can not find $project_name
fi

#end
```
* deploy.sh
```

#!/bin/sh
# author : Donald
# date : 2017.12.27
# desc : Deploy *** Service to tomcat when Jenkins build it success.


if [ $# != 1 ] ; then
echo "[Error] USAGE: $0 service name"
echo "[Info] e.g.: $0 backendService"
exit;
fi

serviceName=''
tomcatName=''

case $1 in
        'backendService')   echo '[Info] Ready to Deploy backendService.'
                            tomcatName='tomcat-backendService'
                            packageName='wiztruck-0.0.1-SNAPSHOT.war'
        ;;
        'cacheService'   )  echo '[Info] Ready to Deploy  cacheService.'
                            tomcatName='tomcat-cacheService'
                            packageName='CacheService.war'
        ;;
        'crawlerService' )  echo '[Info] Ready to Deploy  crawlerService.'
                            tomcatName='tomcat-crawlerService'
                            packageName='CrawlerService.war'
        ;;
        'mailService'    )  echo '[Info] Ready to Deploy mailService.'
                            tomcatName='tomcat-mailService'
                            packageName='EmailService.war'
        ;;
        *                ) echo '[Error] Usage: ./deploy.sh [backendService | cacheService | crawlerService | mailService | again]'
        exit
        ;;
esac



tomcat_path=/opt/app/$tomcatName
project_name=/opt/app/war/$packageName


echo '[Info]--['$project_name'] Deploying '$1'...'
if [ -f $project_name  ]; then
        echo '[Info]--['$project_name'] Deploying' $project_name '...'
        # stop tomcat
        echo '[Info]--['$project_name'] Stop tomcat...'
        bash $tomcat_path/bin/catalina.sh stop
        # ensure proccess stop.
        sleep 2
        info=`ps -ef | grep $tomcatName | grep -v grep | awk '{print $2}'`
        if [ !$info ]; then
                echo '[Info]--['$project_name'] Tomcat has stopped.'
        else
                ps -ef | grep $tomcatName | grep -v grep | awk '{print $2}' | xargs kill -9
        fi
        # delete old ROOT
        echo '[Info]--['$project_name'] Delete old package from '$tomcat_path/webapps/ROOT.war'...'
        rm -rf $tomcat_path/webapps/ROOT $tomcat_path/webapps/ROOT.war
        echo '[Info]--['$project_name'] Copy package to '$tomcat_path/webapps/ROOT.war'...'
        cp $project_name $tomcat_path/webapps/ROOT.war
        # backup
        # echo '[Info]--['$project_name'] Backup war...'
        #mv $tomcat_path/webapps/ROOT.war $tomcat_pathbak/ROOT.war.date +%Y%m%d%H%M%S.bak
        # start tomcat
        echo '[Info]--['$project_name'] Statrt tomcat...'


        if [ ! -f $tomcat_path/logs/catalina.out ]; then
                touch $tomcat_path/logs/catalina.out
        fi
        # nohup bash $tomcat_path/bin/catalina.sh start & tailf $tomcat_path/logs/catalina.out
        nohup bash $tomcat_path/bin/catalina.sh start & tailf $tomcat_path/logs/catalina.out
else
        echo Can not find $project_name
fi

#end
```

### Website 
![image](https://user-images.githubusercontent.com/2770327/34716007-8a580ec6-f569-11e7-93b8-f8864d06820e.png)
