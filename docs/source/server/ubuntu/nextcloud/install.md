<!-- synced from ossmedia wiki page "Nextcloud/教程" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# install

本页面指导如何自建nextcloud

## 安装软件包（依赖）

大部分就是标准的LNMP，

可以参考mediawiki

### 一些必须要安装的软件包

```{code-block} bash
php-sqlite3 php-zip php-gmp php-xml \
php-mbstring php-gd php-dom php-curl php-mysql \
php-gmp php-intl php-imagick \
```

## 软件本体

### 压缩包

从官网下载压缩包并解压

https://nextcloud.com/install/

- 推荐放在 /opt/www下
- 推荐使用软链接，链到 /var/www

### 设置nginx和ssl

官方有文档，ssl用certbot

https://docs.nextcloud.com/server/latest/admin_manual/installation/nginx.html

### 设置数据库

可以myphpadmin

CREATE DATABASE nextcloud;
CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'username'@'localhost';
FLUSH PRIVILEGES;

### 进入 设置向导

访问站点即可

## 后续配置

### 缓存

```{code-block} bash
sudo -u www-data crontab -e
```

然后写上

*/5  *  *  *  * php -f /var/www/nextcloud/cron.php

在 /etc/php/X.Y/mods_available/apcu.ini中

添加

```{code-block} bash
apc.enable_cli = 1
```

在config.php中添加

'memcache.local' => '\OC\Memcache\APCu',

### locale and time

'default_timezone' => 'Asia/Shanghai',
'default_language' => 'zh_CN',

### working time

'maintenance_window_start' => 1,

### remove free account link

'simpleSignUpLink.shown' => false,

### heic 支持

苹果专有的图像格式

安装

```{code-block} bash
 heif-thumbnailer heif-gdk-pixbuf
```

### 软件

```{code-block} bash
export nci="sudo -u www-data php occ app:install "
```

```{code-block} bash
$nci calendar
$nci tasks
$nci appointments
$nci collectives
$nci contacts
$nci registration
$nci groupfolders
$nci deck
$nci spreed #talk
$nci forms
$nci announcementcenter
$nci notes
$nci analytics
$nci money
$nci cospend
$nci external
$nci registration
$nci secrets
$nci terms_of_service
```
