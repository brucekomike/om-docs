<!-- synced from ossmedia wiki page "Mediawiki/Studio" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# mediawiki installation

快速安装脚本，假定环境为Ubuntu 22.04+,最后更新日期，2025-7.17

## Pre installation

### system update

```{code-block} bash
sudo apt update && sudo apt upgrade
export apt_cli="sudo apt install"
$apt_cli nginx mariadb-server composer
$apt_cli php php-fpm php-mysql php-xml php-mbstring php-intl php-curl php-apcu php-gd
```

### proxy scripts

```{code-block} bash
# required for local mandariners, client settings see [[ssh]]
curl -fsSL "ossmedia.cn/set-proxy.sh?raw" | OW_PORT=12321 bash
```

## env init

环境变量,后面的脚本依赖这个,插件列表也在这里，记得改一下，然后存一个自己的版本，新安装的话，好像不需要socialprofile

### 1.43

```{code-block} bash
## edit this part as your wish
export mw_version=REL1_43
export citizen_ver=v2.40.2
export proxyer=
# comment the proxyer below to use the actual proxyer
export proxyer=proxy.sh
export run_as_user="sudo -u www-data $proxyer"

## should not be edited
export git_var="--branch $mw_version --single-branch --depth 1"
```

### 1.44

目前 PreToClip 以及 DPL3 没有 REL1_44 这个分支，需要手动选择 master

```{code-block} bash
## edit this part as your wish
export mw_version=REL1_44
export citizen_ver=v3.1.0
export proxyer=
# comment the proxyer below to use the actual proxyer
export proxyer=proxy.sh
export run_as_user="sudo -u www-data $proxyer"

## should not be edited
export git_var="--branch $mw_version --single-branch --depth 1"
```

### 1.46

```{code-block} bash
## edit this part as your wish
export mw_version=REL1_46
export citizen_ver=v3.20.0
export proxyer=
# comment the proxyer below to use the actual proxyer
export proxyer=proxy.sh
export run_as_user="sudo -u www-data $proxyer"

## should not be edited
export git_var="--branch $mw_version --single-branch --depth 1"
```

## extension select

```{code-block} bash
# extension list
declare -a basictools=("Popups" 
"PreToClip"
"Popups"
"TemplateStyles"
"ConfirmAccount"
"intersection"
"CodeMirror"
"Lockdown"
"JsonConfig"
)
# multi lang pack
declare -a multilang=("Babel"
"cldr"
"CleanChanges"
"Translate"
"UniversalLanguageSelector"
)
declare -a centered_auth=("LDAPAuthentication2"
"Interwiki"
"PluggableAuth"
)
#"BlueSpiceExtendedSearch"
#"JsonConfig"
#"SocialProfile"
```

then have a sellection

```{code-block} bash
extns=("${basictools[@]}")

extns=("${basictools[@]}" "${multilang[@]}")

extns=("${basictools[@]}" "${multilang[@]}" "${centered_auth[@]}")
```

## db init

只有第一次安装需要这个，所以没怎么测试，配置数据库的

### credits

```{code-block} bash
# Set your variables
export db_user="your_username"
export db_name="your_database"
export db_pass=$(openssl rand -base64 12)  # Generates a random password

# MySQL root credentials
export db_root="root"
export db_root_pass="passwd here"
```

## db creation

```{code-block} bash
# Create the database
mysql -u "$db_root" -p"$db_root_pass" -e "CREATE DATABASE IF NOT EXISTS $db_name;"

# Create the user and grant permissions
mysql -u "$db_root" -p"$db_root_pass" -e "CREATE USER IF NOT EXISTS '$db_user'@'localhost' IDENTIFIED BY '$db_pass';"
mysql -u "$db_root" -p"$db_root_pass" -e "GRANT ALL PRIVILEGES ON $db_name.* TO '$db_user'@'localhost';"
mysql -u "$db_root" -p"$db_root_pass" -e "FLUSH PRIVILEGES;"

# Output the generated password
echo "Database: $db_name"
echo "User: $db_user"
echo "Password: $db_pass"
```

## pre wiki upgrade

备份数据库，更新前跑一下，以防万一不是，先进到安装目录

```{code-block} bash
# create the backups dir
$run_as_user mkdir backups
cd backups
```

然后从你的配置文件拉取账号信息自动备份，假定用的mariadb（mysql估计没问题

```{code-block} bash
# Path to your LocalSettings.php file
export conf_file="../LocalSettings.php"
export separator="'"
# might be '"' at 1.41, and "'" in 1.42
```

```{code-block} bash
# Extract database credentials
export db_name=$($run_as_user grep "\$wgDBname" "$conf_file" | awk -F $separator '{print $2}')
export db_user=$($run_as_user grep "\$wgDBuser" "$conf_file" | awk -F $separator '{print $2}')
export db_pass=$($run_as_user grep "\$wgDBpassword" "$conf_file" | awk -F $separator '{print $2}')

timestamp=$(date +%Y%m%d_%H%M%S)
sql_bak="backup_${timestamp}.sql"
xml_bak="backup_${timestamp}.xml"

$run_as_user mysqldump --user=$db_user --password=$db_pass $db_name | $run_as_user tee $sql_bak > /dev/null
$run_as_user mysqldump --user=$db_user --password=$db_pass $db_name --xml | $run_as_user tee $xml_bak > /dev/null
```

## main

安装主要部分，本体、插件、皮肤

```{code-block} bash
# get the mediawiki
cd /opt/www
#$run_as_user git clone https://gerrit.wikimedia.org/r/mediawiki/core.git \
$run_as_user git clone https://github.com/wikimedia/mediawiki.git \
$git_var mediawiki-$mw_version

# get vendor lib
cd mediawiki-$mw_version
# first update all submodule
$run_as_user git submodule update --init --recursive --depth 1

# composer way, in use
$run_as_user composer install --no-dev
# git way, commented
#$run_as_user git clone https://gerrit.wikimedia.org/r/mediawiki/vendor.git $git_var 

## get the extensions

cd extensions

export repo_url=https://github.com/wikimedia/mediawiki-extensions-
for extn in "${extns[@]}"; do
  echo installing extension: $extn
  $run_as_user git clone $repo_url$extn $extn $git_var
done

export git_var="--single-branch --depth 1"
# crawler protection
export repo_url=https://github.com/mywikis/CrawlerProtection
$run_as_user git clone $repo_url $git_var
# dpl4
export repo_url=https://github.com/Universal-Omega/DynamicPageList4.git
$run_as_user git clone $repo_url $git_var

# extender
export get_repo="git clone https://github.com/octfx/mediawiki-extensions-TemplateStylesExtender"
$run_as_user $get_repo $git_var TemplateStylesExtender

# misctools
export repo_url=https://github.com/brucekomike/MiscTools
$run_as_user git clone $repo_url --single-branch --depth 1

## extentions install
for dir in */; do
  if [ -d "$dir" ]; then
    echo "Entering directory: $dir"
    cd "$dir"
    # Check if composer.json exists
    if [ -f "composer.json" ]; then
      $run_as_user composer install --no-dev
    else
      echo "No composer.json found in $dir, skipping..."
    fi
    cd ..
  fi
done

## get skin
cd ../skins

# citizen
export repo_url=https://github.com/StarCitizenTools/mediawiki-skins-Citizen
$run_as_user git clone $repo_url $git_var Citizen

# back to the main dir
cd ..
```

## post installation

just enable what your want, and config as other pages discribed

## post upgrade

### 复制文件

命令可以用这个

```{code-block} bash
$run_as_user cp <old_dir> <new_dir>
```

检查列表(相对路径)

```{code-block} bash
/LocalSettings.php
/resources/assets/*
```

### update scripts

最后运行更新脚本

```{code-block} bash
$run_as_user php maintenance/run.php update
```

### linking

替换软链接上架网站 XD

```{code-block} bash
# link the installation to /var/www
cd ..
sudo rm /var/www/mediawiki
sudo ln -s /opt/www/mediawiki-$mw_version /var/www/mediawiki
```
