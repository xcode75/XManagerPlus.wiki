## 使用aaPanel手动部署

```
aaPanel是宝塔(bt.cn)的国际版本

1.配置aaPanel
你需要在 aaPanel 选择你的系统获得安装方式。这里以 CentOS 7+ 作为系统环境进行安装。
	
☑️ 请务必使用 CentOS 7+ 安装aaPanel，其他系统可能会有未知问题。
最新脚本可以在aaPanel官网获取

yum install -y wget && wget -O install.sh http://www.aapanel.com/script/install_6.0_en.sh && bash install.sh

安装完成后我们登陆 aaPanel 进行环境的安装。

选择使用LNMP的环境安装方式勾选如下信息

☑️ Nginx / Apache
☑️ MySQL
☑️ PHP 7.4

选择 Fast 快速编译后进行安装。

2.安装Ioncube 、fileinfo
aaPanel 面板 > App Store > 找到PHP 7.3点击Setting > Install extentions > Ioncube ,fileinfo 进行安装。

3.解除被禁止的函数
aaPanel 面板 > App Store > 找到PHP 7.3点击Setting > Disabled functions 将 putenv proc_open system 从列表中删除。

4.添加站点
aaPanel 面板 > Website > Add site。

在 Domain 填入你指向服务器的域名
在 Database 选择MySQL
在 PHP Verison 选择PHP-7.4

重启一下 PHP

通过SSH登录到服务器后访问站点路径如：/www/wwwroot/你的站点域名。

以下命令都需要在站点目录进行执行。

# 删除目录下文件
chattr -i .user.ini
rm -rf .htaccess 404.html index.html .user.ini

执行命令从 Github 克隆到当前目录。

git clone https://github.com/xcode75/XManager.git tmp -b v5 && mv tmp/.git . && rm -rf tmp && git reset --hard

composer安装
php composer.phar update

cd /www/wwwroot/你的站点域名/storage/geodata
unzip ip2locips.zip

将网站目录下的 /www/wwwroot/你的站点域名/smarty_internal_resource_file.php 文件复制到 /www/wwwroot/你的站点域名/vendor/smarty/smarty/libs/sysplugins 目录下
cp /www/wwwroot/你的站点域名/smarty_internal_resource_file.php  /www/wwwroot/你的站点域名/vendor/smarty/smarty/libs/sysplugins/

设置网站目录权限为 777 
chmod -R 777 /www/wwwroot/你的站点域名

编辑配置 /www/wwwroot/你的站点域名/config/config.php，填入数据库信息(你要开XManager的备份,数据库必须用root和root密码)。

数据库导入/www/wwwroot/你的站点域名/sql/xmanager.sql  必须用phpmyadmin, 别用aapanal导入sql

6.配置站点目录及伪静态
添加完成后编辑添加的站点 > Site directory > Running directory 选择 /public 保存。

添加完成后编辑添加的站点 > URL rewrite 填入伪静态信息。

## nginx

location / {
    try_files $uri /index.php$is_args$args;
}

重启一下 nginx
service nginx restart
systemctl restart nginx


7.配置定时任务
aaPanel 面板 > Cron

* * * * * cd /www/wwwroot/你的站点域名 && php cron.php 1 >> /dev/null 2>&1

可以在 /www/wwwroot/你的站点域名/cron.php编辑cronjob时间

创建管理员
cd /www/wwwroot/你的站点域名
php bin/consoles.php createAdmin

设置 Telegram Webhook
cd /www/wwwroot/你的站点域名
php bin/consoles.php setTelegram

管理后端,系统设置->通知设置->通知方式->Telegram信息
群组会话ID TG Chat ID TG 机器人bot发 /ping 获得ID
群组 TG Group ID: 在TG群组添加bot然后 /ping 获得ID
TG密钥 BotFather获得密钥(token)

````

```
### 其他命令

Available commands:
  backup        Backup Database/备份数据库
  clearlogs     Clear Database Logs/清除数据库日志
  completion    Dump the shell completion script
  createAdmin   Create Admin Account/创建管理员帐户
  datareset     Users Data Reset/用户流量重置
  datastatus    Used Data Status/使用流量状态
  datautoreset  Users Data AutoReset/用户流量自动重置
  downloadapps  Download Apps/下载应用程序
  expirestatus  Users Data Expire Status/用户流量过期状态
  serverstatus  Check Server Status/检查服务器状态
  setTelegram   Setup Telegram Webhook/设置Telegram Webhook
  update        Update XManager/更新XManager
  updateRate    Update Exchange Rates/更新汇率
  versioncheck  Check XManager Update/检查XManager新版本

````

