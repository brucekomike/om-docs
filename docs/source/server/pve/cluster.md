# 集群拓扑

整个私有集群跑在一台 Proxmox VE 宿主机上，虚拟机与容器都在同一个 NAT 内网段
`192.168.24.0/24` 里，只有少数专用节点承担对外职责。下面表格中的地址来自
`~/.ssh/config.d/lifclub`，端口为 2026-10-29 只读探测结果。

```
public  *.lifclub.cn
  |
  +-- frp gateway ..... 192.168.24.2    frps :12048, vhost :80/:443
  +-- nginx reverse ... 待确认           反代内网服务与 PVE :8006
  +-- apt cache ....... 192.168.24.3    apt-cacher-ng :3142

NAT 内网段 192.168.24.0/24（Proxmox vmbr）
  |
  +-- pvehost ......... 192.168.24.99   PVE 宿主，:8006
  +-- lif-ct-gentoo ... 192.168.24.50   二进制包主机，:80
  +-- weblate ......... 192.168.24.22   翻译平台
  +-- runner-debian ... 192.168.24.10   GitLab CI runner
  +-- runner-ubuntu ... 192.168.24.11   GitLab CI runner
```

## 专用基础服务

这三类服务各自独占一个节点，业务虚拟机只作为客户端接入，不自行重复承担这些职责。

| 角色 | 地址 | ssh 别名 | 对外端口 | 说明 |
|---|---|---|---|---|
| apt 缓存 | `192.168.24.3` | `apt-cache` | `3142` | apt-cacher-ng（探测到 3142 开放，即其默认端口）；`80` 未开放 |
| frp 代理网关 | `192.168.24.2` | `frp-gateway` | `12048`、`80`、`443` | frps 服务端，公网隧道入口 |
| nginx 反向代理 | 待确认（候选 `main-server` `192.168.24.7`） | `main-server` | `80`、`443` | 承接 `*.lifclub.cn` 域名，回源到内网服务与 PVE |

PVE 宿主 `192.168.24.99` 通过 nginx 反代暴露管理界面（wiki 页面 `Nginx/proxmox` 的实配片段）：

```nginx
server {
    listen 80;
    listen [::]:60;
    server_name amdyes.lifclub.cn;
    proxy_redirect off;
    location / {
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_pass https://192.168.24.99:8006;
        proxy_buffering off;
        client_max_body_size 0;
        proxy_connect_timeout  3600s;
        proxy_read_timeout  3600s;
        proxy_send_timeout  3600s;
        send_timeout  3600s;
    }
}
```

经 frp 转发的 HTTP 服务需要在 nginx 侧还原真实来源地址（见 `Nginx/frp`）：

```nginx
set_real_ip_from  10.0.0.0/8;
set_real_ip_from  172.16.0.0/12;
set_real_ip_from  127.0.0.0/8;
set_real_ip_from  192.168.0.0/16;
real_ip_header    X-Forwarded-For;
```

## NAT 网段内的业务节点

其余服务全部落在同一个 NAT 段，不直接暴露到公网，需要公网访问时走上面的 frp 网关或 nginx 反代。

| 用途 | 地址 | ssh 别名 | 登录用户 |
|---|---|---|---|
| PVE 宿主机 | `192.168.24.99` | `pvehost` | `root` |
| Weblate 翻译平台 | `192.168.24.22` | `weblate` | `brucekomike` |
| GitLab CI runner（Debian） | `192.168.24.10` | `runner-debian` | `root` |
| GitLab CI runner（Ubuntu） | `192.168.24.11` | `runner-ubuntu` | `root` |
| Gentoo 二进制包主机 | `192.168.24.50` | `lif-ct-gentoo` | `root` |

这些节点上的容器化服务（MediaWiki、Nextcloud、GitLab、Casdoor、Rustpad、Trilium 等）
由 {doc}`容器化部署方案 <../containers/index>` 统一管理。

## 客户端接入 apt 缓存

内网任意 Debian/Ubuntu 节点装好系统后，把 apt 指向缓存机即可，避免每台机器重复下载同一批包：

```{code-block} bash
echo 'Acquire::http::Proxy "http://192.168.24.3:3142";' | sudo tee /etc/apt/apt.conf.d/95apt-cacher-ng
sudo apt update
```

缓存机自身若需再走一层上游代理，配置 `/etc/apt-cacher-ng/acng.conf`：

```{code-block} bash
Proxy: http://custom.local:<port>
```

`deb` 源里写了 `https://` 的仓库同样经过 3142 转发；需要清空缓存目录时参考 wiki 页面
`Aptcacher` 的 remove cache 一节。

## 通过 frp 网关对外发布

frps 在服务端节点上的关键参数（模板见 om-ct 仓库 `conf/frp-templates/frps.toml`）：

```{code-block} bash
bindPort        = 12048        # frpc 控制/数据端口
vhostHTTPPort   = 80           # 按域名转发的 HTTP
vhostHTTPSPort  = 443
auth.method     = "token"
allowPorts = [
  { single = 80 },
  { single = 443 },
  { start = 20000, end = 30000 }   # 随机的 tcp 转发端口落在这里
]
```

业务节点上的 frpc 指向网关，端口用 20000–30000 区间内的转发结果，例如
`gitlab.lifclub.cn` 的 ssh 入口就是 `22384`：

```{code-block} bash
Host lif-server
  Hostname gitlab.lifclub.cn
  User brucekomike
  Port 22384
```

## 待确认与只读核对

- nginx 专用节点的主机名与地址尚未在任何配置里标注，需要补进本表。
- 判断节点在线与否用的是 `ping` 与 `nc -z`，与 ssh 认证无关：`.2`、`.7` 无路由且 `22` 端口不通，
  而同段的 `.3` / `.99` / `.50` 两者都正常，所以更像那两台关机，而不是网络故障。
- 各节点上究竟跑了哪些服务（例如 nginx 到底在哪台）**尚未核实**：这些别名用
  `~/.ssh/keys/tjut/ct`，而 `ssh-add -l` 里只有 `lif@brucekomike` 一把密钥，因此登录后 `ssh` 报
  `Permission denied (publickey,password)`。要确认角色，先把该密钥加入 agent，或用
  `Workspace/om/omssh` 那套 profile。

核对端口与别名（只读，可在笔记本上直接跑）：

```{code-block} bash
for h in 192.168.24.3 192.168.24.99 192.168.24.50; do
  printf '%s ' "$h"; timeout 3 nc -z -w2 "$h" 3142 && echo "3142 OPEN" || echo "3142 closed"
done
ssh-add -l                      # 看 agent 里到底加载了哪些密钥
ssh -G apt-cache | grep -E '^(hostname|user|port|identityfile)'
```
