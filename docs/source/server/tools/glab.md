# glab 基本操作

本文覆盖登录、建仓库 / push / pull、下载构建产物（artifact）、以及令牌的轮换。
所有命令均在 `/usr/bin/glab` **1.53.0** 上验证，服务端三台实例均为 **GitLab 19.5.1**（2026-10-28 复核）。

标注 **⚠ 会改状态** 的命令会改动服务端或凭据，本文只验证了参数与调用形式，没有实际执行。

## 确认登录状态

```{warning}
`glab auth status` 在这个 build 上不可信：三台**能正常工作**的主机全部打印
`! Invalid token provided in configuration file.`，而同一个令牌调用 API 完全正常。
```

要判断凭据是否可用，用一次真实 API 往返代替：

```
glab auth status                                # 会误报 Invalid token
glab api --hostname gitlab.motewiki.cn user | jq -r '.username'   # 真正可靠的检查
```

当前各主机使用的令牌与轮换权限（`glab api --hostname <主机> personal_access_tokens/self`）：

| 主机 | 用户 | 令牌 | `self_rotate` 权限 |
|---|---|---|---|
| `gitlab.motewiki.cn` | `brucekomike` | `x17pro`，2027-01-01 到期 | 有 |
| `gitlab.tjaicc.cn` | `root`（管理员） | `x17pro`，2027-01-01 到期 | **没有** |
| `gitlab.ossmedia.cn` | `brucekomike` | `x17pro`，2027-01-01 到期 | 有 |
| `gitlab.com` | — | 未配置令牌 | — |

## 指定主机（参数不统一）

不同子命令选择主机的机制不一样，猜错得到的报错看起来像认证失败：

| 命令 | 指定方式 | 说明 |
|---|---|---|
| `glab api` | `--hostname` | 任意目录可用 |
| `glab token …` | `-R <主机>/<owner>/<repo>` | **不接受 `--hostname`**，会报 `unknown flag` |
| `glab repo create` | `GITLAB_HOST` 环境变量 | 无 `--hostname`，也无 `-R` |
| `glab config …` | `--host` | 用 `--hostname` 会报未知参数 |
| `mr` / `issue` / `ci` / `job` | `-R owner/repo` | 仓库级命令 |

```
glab api --hostname gitlab.ossmedia.cn 'projects?membership=true'
glab token list -U @me -R gitlab.tjaicc.cn/root/x        # -U 模式下 -R 只取主机部分
```

两个已验证的坑：

- **`glab token` 必须在 git 目录里，或者带 `-R`。** 在非仓库目录里只设 `GITLAB_HOST` 会直接失败：
  `fatal: not a git repository`。若当前仓库的 remote 与 `GITLAB_HOST` 不是同一主机（例如在 om-docs 这种
  GitHub 仓库里），会报 `none of the git remotes correspond to the GITLAB_HOST environment variable`。
- **`glab api` 完全忽略所在目录**，永远按 `--hostname` / `GITLAB_HOST` / 配置里的默认主机走。

`~/.bashrc` 里的 `glmw`、`gloss`、`glaicc`、`gllif` 是 **shell 函数**，只在交互式 shell 中存在。
脚本、cron、非交互 `bash -c` 里取不到它们，要写成展开形式：

```
GITLAB_HOST=gitlab.motewiki.cn glab api user
```

## 登录

```
# 直接给令牌
glab auth login --hostname gitlab.ossmedia.cn --token '<PAT>' --git-protocol https

# 或从标准输入读，避免令牌进入 shell 历史与 ps
printf '%s' '<PAT>' | glab auth login --hostname gitlab.ossmedia.cn --stdin --git-protocol https

glab config set host gitlab.motewiki.cn --global     # 设定裸命令的默认主机
```

⚠ 会改状态 —— 重新登录会覆盖 `~/.config/glab-cli/config.yml`（权限 600）里该主机的条目。
这个文件含明文令牌，不要 `cat` 出来贴进任何记录里。

`--use-keyring` 在本机不可用：它会以 `set 'client_id' first …` 提前退出；而且系统钥匙串在非登录
会话（cron、agent shell）里取不到，等于把认证弄坏。保持现在的 600 配置文件即可。

登录完用 API 往返确认，不要信 `auth status`。

## 建仓、push、pull

`glab repo create` **没有** `--hostname`，命名空间的参数是 `--group`（不是 `--namespace`）。
用它建私有仓库：

```
cd my-new-repo
GITLAB_HOST=gitlab.ossmedia.cn glab repo create my-new-repo --private --defaultBranch main
```

⚠ 会改状态。已知的坑（2026-10-19 验证）：**`repo create` 不会给本地仓库加 remote。**
它会打印 `✓ Created repository …`，但 `git remote -v` 是空的，`--remoteName origin` 只在已有
remote 时才起作用。所以要自己补：

```
git remote add origin https://gitlab.ossmedia.cn/<owner>/my-new-repo.git
GIT_TERMINAL_PROMPT=0 git push -u origin main        # ⚠ 会改状态
```

需要可重复的脚本化建仓时，直接用 API 更稳：

```
glab api projects --method POST --hostname gitlab.ossmedia.cn \
  -f name=my-new-repo -f path=my-new-repo -f namespace_id=34 \
  -f visibility=private -f default_branch=main
```

**push / pull 不是 glab 的子命令**（顶层只有 `repo clone`）。认证由 glab 注册的 per-host git
凭据助手完成，已验证长期生效：

```
git config --global --get-regexp 'credential\.https://gitlab.*\.helper'
# credential.https://gitlab.motewiki.cn.helper !/usr/bin/glab auth git-credential  （三台都有）

GIT_TERMINAL_PROMPT=0 git ls-remote https://gitlab.motewiki.cn/brucekomike/heytime-docs.git   # 只读验证
```

不要再配 `~/.netrc`：助手已经够用，而 `.netrc` 会把同一个密钥复制一份给 `curl`、`wget`、`docker`
读取，扩大暴露面。

克隆：

```
glab repo clone <owner>/<repo>            # 主机来自 GITLAB_HOST / 配置默认主机
```

## 下载构建产物

两条路径，产物形态**不一样**。

原生命令会**自动解压**到目标目录，不会留下 zip：

```
glab job artifact main build_docs -R gitlab.ossmedia.cn/lifclub/project-docs --path=./out/
```

已验证：跑完得到 `html-docs/` 目录，没有 `.zip` 文件。两个细节：

- `glab ci artifact` 已废弃，会提示改用 `glab job artifact`。
- 它的别名是 **`push`**，所以 `glab job push main build_docs` 是**下载产物**，与 `git push` 无关。

API 路径拿到的是**原始 zip**。这个 build 的 `glab api` **没有 `--output`**（`--output x.zip`
静默不写文件，仍然退出 0），必须用标准输入输出重定向：

```
glab api --hostname gitlab.ossmedia.cn \
  'projects/51/jobs/artifacts/main/download?job=build_docs' > artifacts.zip

file -b artifacts.zip          # 应为 Zip archive data
python3 -c "import zipfile;print(zipfile.ZipFile('artifacts.zip').namelist()[:5])"
```

项目可以用数字 id（`51`）或 URL 编码的完整路径（`lifclub%2Fproject-docs`），两种都已验证返回
同样的 243897 字节。

只取归档里的单个文件（已验证取回 20114 字节的 HTML）：

```
glab api --hostname gitlab.ossmedia.cn \
  'projects/51/jobs/artifacts/main/raw/html-docs/index.html?job=build_docs' > index.html
```

**不要用** `projects/:id/artifacts/download?job=<name>`：在 GitLab 19.5.1 上实测返回
`glab: HTTP 404`，而 404 的响应体仍会被重定向写进文件。所以每次都要检查字节数和 `file -b`，
退出码不足以说明成功。

## 令牌：查看、新建、轮换、吊销

`glab token` 提供 `list`、`create`、`rotate`、`revoke`。`-U @me` 表示个人令牌，`-g <group>`
表示群组令牌，`-R <主机>/o/r` 选择主机。

```
glab token list -U @me -R gitlab.ossmedia.cn/<owner>/x -a      # -a 只看激活的
glab token list -U @me -R gitlab.ossmedia.cn/<owner>/x -F json | jq -r '.[]|"\(.id) \(.name) \(.expires_at)"'

# ⚠ 会改状态：新建令牌，并且只在输出里打印一次
glab token create desk-laptop -U @me -R gitlab.ossmedia.cn/<owner>/x \
  -S read_repository,write_repository,api,read_api,self_rotate -D 720h
```

**轮换需要 `self_rotate` 权限**，这就是新建时要把这个 scope 一起加上的原因。上表显示
motewiki 与 ossmedia 的当前令牌有这个 scope，tjaicc 的没有。按 GitLab 的 scope 规则推断，在那台
主机上轮换自己正在用的令牌会被拒绝 —— 这一条**没有实测**，因为验证它就必须真的轮换一次线上凭据。
管理员轮换**别人**的令牌是另一条路径。

```
# ⚠ 会改状态：轮换 <名称|id>，新的令牌值打印一次
glab token rotate x17pro -U @me -R gitlab.ossmedia.cn/<owner>/x -D 720h
```

先想清楚风险：**轮换正在使用的令牌会立即吊销它**，在新值存回去之前 glab 和所有
`git push` / `pull` 都会失败。新值只打印一次，无法再次查看。按这个顺序做：

```
NEW=$(glab token rotate <name|id> -U @me -R gitlab.ossmedia.cn/<owner>/x -D 720h)   # ⚠ 会改状态
printf '%s' "$NEW" | glab auth login --hostname gitlab.ossmedia.cn --stdin --git-protocol https
glab api --hostname gitlab.ossmedia.cn user | jq -r '.username'      # 确认新令牌可用
git ls-remote https://gitlab.ossmedia.cn/lifclub/project-docs.git    # 确认凭据助手也换过来了
```

取值用默认的 `text` 格式（按 `--help` 只输出令牌值）；`-F json` 输出的是元数据。本文**没有**实际
验证 JSON 里哪个字段承载令牌值，因为验证它就等于真去轮换一次线上凭据。

同名的多个令牌要用 **id** 指定：motewiki 上 `p14s` 有两条（id 2 和 3），按名字操作会歧义。

```
# ⚠ 会改状态：不可撤销
glab token revoke <name|id> -U @me -R gitlab.ossmedia.cn/<owner>/x
```

批量清理已失效的令牌：

```
glab token list -U @me -R gitlab.motewiki.cn/<owner>/x -F json | jq -r '.[]|select(.active==false)|.id'
```

## 与旧笔记不一致之处（2026-10-28 复核）

- 三台实例都升到 **GitLab 19.5.1**（旧笔记记录的是 19.3.1 / 19.4.1）。
- `auth status` 的假 `! Invalid token` 现在**三台都有**，不再只是 motewiki 和 tjaicc。
- 本文新增：`glab token`（list/create/rotate/revoke）在 1.53.0 上可用，且**不认 `--hostname`**。
- 本文新增：`glab ci artifact` 已废弃 → `glab job artifact`，而且原生命令是**解压**产物而不是保存 zip。
- 仍然成立：`glab api` 没有 `--output`；`repo create` 不会自动接上 remote。
