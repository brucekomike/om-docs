<!-- mirrored from om-ct c2497ff (2026-08-31) by wiki-editor/sync-omct.py -->
# 容器化部署 (om-ct)

本节内容来自 [om-ct](https://github.com/brucekomike/om-ct) 仓库，描述的是一套**容器化**部署方案：
Docker Compose 负责应用本身，`compose/gen-env.sh` 渲染各服务的 `.env`，`conf/*/copy.sh` 渲染 nginx、frp、ldap 配置。

本站其余页面（`server/ubuntu/*` 等）记录的是裸机安装流程，两者是**并列的两种部署方式**，不要混用：容器方案下不需要在宿主机 `apt install` 这些服务。

文中出现的 `compose/`、`conf/`、`bin/` 等路径均相对 om-ct 仓库根目录，不在本文档站点内。

```{warning}
**已弃用 / Deprecated:** `keycloak`、`openldap` —— 统一登录现已改用 **Casdoor**，下列参考页仅作历史记录保留。
```

```{toctree}
:maxdepth: 2
:caption: manual

manual/01-inspect-compose
manual/02-inspect-conf
manual/03-choose
manual/04-config-nginx
manual/05-config-frp
manual/06-post-install
manual/07-use-frp-proxy
manual/08-use-mediawiki
```

```{toctree}
:maxdepth: 2
:caption: reference

reference/00-frp
reference/01-nginx
reference/02-nextcloud
reference/03-mediawiki
reference/04-gitlab
reference/05-weblate
reference/06-trilium
reference/07-keycloak
reference/08-openldap
reference/09-dev-ct
```
