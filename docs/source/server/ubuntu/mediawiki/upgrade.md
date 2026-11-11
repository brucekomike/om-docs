<!-- synced from ossmedia wiki page "Mediawiki/升级" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# upgrade

本文讲述如何更新mediawiki

## 准备

### 下载工具

确保有能用的下载工具

- wget
- curl
- ftp/ftps
- sftp
- 其他工具，能用就行

### 前置内容

请从Mediawiki官网查看最新消息，以下为1.43版本时的翻译版本：

- 检查依赖
- 阅读发行说明
- 阅读更新须知
- 备份已有的文件和数据库
- 解包新版本的文件
- 运行更新脚本
- 测试更新
- 可选：移除旧版内容

## 更新实操

### 检查软件版本

截至1.43, ubuntu 22.04以上即可

### 阅读更新日志

不说了

### 运行所有待运行的计划任务

runjobs.php

### 备份数据库

```{code-block} bash
export db_user=
export db_pass=
export wiki_db=
timestamp=$(date +%Y%m%d_%H%M%S)
sql_bak="backup_${timestamp}.sql"
xml_bak="backup_${timestamp}.xml"
```

```{code-block} bash
mysqldump --user=$db_user --password=$db_pass $wiki_db > $sql_bak
mysqldump --user=$db_user --password=$db_pass $wiki_db --xml > $xml_bak
```

### 解包新版本

参见../安装

或许可以都迁移到git

### 安装插件

少量插件可以手动安装

多了还是用git合适

<https://www.mediawiki.org/wiki/Download_from_Git>

### Localsettings

一般来说复制就行，如果版本差的太多的话，重新建立一个，然后把配置改上。

### 运行更新脚本

可以命令行（推荐），也可以用/mw-config
