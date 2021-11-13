```
Download and Extract  https://github.com/xcode75/XManager/raw/upgrade/Upgrade.zip


1. Manually Backup Database

2. Open UPGRADE_1.sql and edit `manager` , replace  with your database name eg.`xpanel` and save file

3. Import UPGRADE_1.sql to your database

4. Import UPGRADE_2.sql to your database

5. Manually upload Upgrade.php and Xcat.php to your webroot  Command directory.  /home/admin/web/aaa.xyz.com/public_html/app/Provider/Command

6. Give file permission . chmod -R 777 /home/admin/web/aaa.xyz.com/public_html

7. upgrade the database by executing shell command: php cronjob upgrade

8. Import UPGRADE_3.sql to your database

9. Export database to use with XManager v4 

```


```
下载并解压 https://github.com/xcode75/XManager/raw/upgrade/Upgrade.zip

1.手动备份数据库

2.打开UPGRADE_1.sql并编辑 `manager`，换用你的数据库名替 比如 `xpanel` 并保存文件

3. 将 UPGRADE_1.sql 导入你的数据库

4. 将 UPGRADE_2.sql 导入你的数据库

5.手动上传Upgrade.php和Xcat.php到你的webroot Command目录。 /home/admin/web/aaa.xyz.com/public_html/app/Provider/Command

6. 授予文件权限。 chmod -R 777 /home/admin/web/aaa.xyz.com/public_html

7.执行shell命令升级数据库：php cronjob upgrade

8. 将 UPGRADE_3.sql 导入你的数据库

9. 导出数据库

```

```
NB:

After updating database you can export as sql file and use with XManager v4. Remember to update Xray backend for all servers to v0.7.2.1
更新数据库后，您可以导出为sql文件并与XManager v4一起使用。记得将所有服务器的Xray后端更新到 v0.7.2.1

``