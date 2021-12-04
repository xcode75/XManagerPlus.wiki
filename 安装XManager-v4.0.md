### 要求
```
安装Ioncube Loader 
系统CentOS 7x64 / Ubuntu 18.04+
安装Ngnix 或 Apache
安装PHP 7.4 
安装Database(mysql or mariab)
安装Cron
````


```
#IONCUBE LOADER 7.4

cd /tmp
wget http://downloads3.ioncube.com/loader_downloads/ioncube_loaders_lin_x86-64.tar.gz
tar xfz ioncube_loaders_lin_x86-64.tar.gz
php -i | grep extension_dir  #获取php扩展路径   比如 /usr/lib64/php/modules/
cp /tmp/ioncube/ioncube_loader_lin_7.4.so     /usr/lib64/php/modules/    ###这里主要写你自己的系统的 path
php.ini  添加   zend_extension = /usr/lib64/php/modules/ioncube_loader_lin_7.4.so    ###这里主要写你自己的系统的 path

````
### 安装

```


通过SSH登录到服务器后访问站点路径如：
cd /home/xxxx/xxx

执行命令从 Github 克隆到当前目录。
git clone https://github.com/xcode75/XManager.git tmp -b v4 && mv tmp/.git . && rm -rf tmp && git reset --hard

composer安装
php composer.phar install

unzip /home/xxxx/xxx/storage/geodata/ip2locips.zip

导入 sql 目录下的 sql/xmanager.sql

设置网站目录权限为 777 
chmod -R 777 /home/xxxx/xxx

将网站目录下的 smarty_internal_resource_file.php 文件复制到 /vendor/smarty/smarty/libs/sysplugins 目录下
cp smarty_internal_resource_file.php /home/xxxx/xxx/vendor/smarty/smarty/libs/sysplugins

编辑 XManager 的配置 config/config.php，填入数据库信息。

===============================
-   NGINX

打开nginx Configroot那一行改为
root /home/xxxx/xxx/public;
编辑添加的站点下面这一段到
location / {
    try_files $uri $uri/ /index.php$is_args$args;
}

重启一下 nginx
service nginx restart
systemctl restart nginx

================================
 - APACHE

## .htaccess
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]

## /etc/apache2/apache2.conf 
<Directory /var/www/public>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>

sudo service apache2 restart
===============================


```

### Cronjob
```
crontab -e ，添加以下四段
0 */1 * * * php /home/xxxx/xxxx/xmanager backup
0 */1 * * * php /home/xxxx/xxxx/xmanager rate
*/1 * * * * php /home/xxxx/xxxx/xmanager checkjob
59 23 * * * php /home/xxxx/xxxx/xmanager dailyjob
*/10 * * * * php /home/xxxx/xxxx/xmanager versioncheck
59 23 * * * php /home/xxxx/xxxx/xmanager cleanlogs

```
### 其他命令
```
创建管理员
php xmanager createAdmin

下线应用
php xmanager downloadApps

设置 Telegram
php xmanager setTelegram

管理后端,系统设置->通知设置->通知方式->Telegram信息
群组会话ID TG Chat ID TG 机器人bot发 /ping 获得ID
群组 TG Group ID: 在TG群组添加bot然后 /ping 获得ID
TG密钥 BotFather获得密钥(token)

```