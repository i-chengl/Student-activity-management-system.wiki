# 开发环境
## 推荐软件&语言
* IDE 推荐：[eclipse-php](http://www.eclipse.org/downloads/packages/eclipse-php-developers/mars1) /phpstorm / php studio
* 服务器：apache
* 数据库：mysql
* 语言：PHP（php5.4.``0以上版本）
* 推荐集成开发环境：[wamp](http://www.xiazaiba.com/html/27954.html#j_down_list)/LAMP

## 服务器配置步骤
_（由于软件安装位置不同，使用$root作为wamp安装根目录进行说明，下同）_  

1. 修改服务器（apache）配置文件httpd.conf    
     开启权限，否则可能导致403错误！->找到$root/bin/apache/Apaache2.2.21/conf/httpd.conf文件，修改(190行或者240行左右)  

`<Directory />     

  AllowOverride None-> AllowOverride all  

  Deny from all->allow from all或者Require all Denied->Require all granted   

</Directory>`  
    开启虚拟主机，找到  

`# Virtual hosts  `  

`#Include conf/extra/httpd-vhosts.conf`  

将第二行#号注释去掉  

2.配置虚拟主机  

