<!-- synced from ossmedia wiki page "Overleaf" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# overleaf

overleaf是一个便于使用的在线latex编辑环境。

## 安装

官方推荐使用 overlif toolkit进行安装

https://github.com/overleaf/toolkit/

### 修改配置文件

variables.env,设置反代和smtp

```{code-block} bash
## Set for TLS via nginx-proxy
OVERLEAF_BEHIND_PROXY=true
OVERLEAF_SECURE_COOKIE=true

OVERLEAF_EMAIL_SMTP_HOST=smtp.qiye.example.com
OVERLEAF_EMAIL_SMTP_PORT=465
OVERLEAF_EMAIL_SMTP_SECURE=true
OVERLEAF_EMAIL_SMTP_USER=noreply@example.com
OVERLEAF_EMAIL_SMTP_PASS=password
OVERLEAF_EMAIL_SMTP_NAME=example.com
OVERLEAF_EMAIL_SMTP_LOGGER=true
```

overleaf.rc,改个端口号

```{code-block} bash
OVERLEAF_DATA_PATH=data/overleaf
SERVER_PRO=false
OVERLEAF_LISTEN_IP=127.0.0.1
OVERLEAF_PORT=8889
```

## 添加Latex依赖

找到你的容器

```{code-block} bash
docker ps
```

attach进去开个shell

```{code-block} bash
docker exec -it <container_id_or_name> /bin/bash
```

更新然后安装tex包

```{code-block} bash
tlmgr update --self

tlmgr install ctex xecjk
```

## 常用latex包

中文支持

```{code-block} bash
ctex xecjk
```

常用

```{code-block} bash
subfig caption cite cases float overpic eepic \
listings graphicx amsmath svg \
transparent gbt7714 enumitem titlesec titletoc \
collcell xparse etoolbox \
multirow ragged2e bm mathrsfs booktabs setspace \
jknapltx polyglossia
```

### 部分字体也可以用 tlmgr 安装

```{code-block} bash
noto tinos
```

## 字体

```{code-block} bash
fonts-noto-cjk fonts-noto-cjk-extra fonts-lxgw-wenkai
```
