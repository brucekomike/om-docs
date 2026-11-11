<!-- mirrored from om-ct c2497ff (2026-08-31) at docs/source/reference/07-keycloak.md by wiki-editor/sync-omct.py; om-ct upstream holds the original -->
# keycloak

```{warning}
**Deprecated — 已弃用.** 统一登录（unified login）现已改用 **Casdoor**，本页仅作为历史记录保留。
Unified login now runs on **Casdoor**; this page is kept for reference only.
```
## 初始化
由 `gen-env.sh` 生成 `keycloak.yaml`，站点地址为 `auth.$MURL`（`KEYCLOAKURL`），数据库为 postgres。

- 管理员账号在 `templates/.env.keycloak` 中配置：`KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD`。
- 独立开发变体：`zb-keycloak.yaml`（`start-dev` 模式，直接暴露 8080 端口，并自带 openldap）。
