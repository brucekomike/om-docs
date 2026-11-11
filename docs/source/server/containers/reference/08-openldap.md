<!-- mirrored from om-ct c2497ff (2026-08-31) at docs/source/reference/08-openldap.md by wiki-editor/sync-omct.py; om-ct upstream holds the original -->
# openldap

```{warning}
**Deprecated — 已弃用.** 此 openldap 为旧 Keycloak 统一登录的 LDAP 后端；统一登录现已改用 **Casdoor**，本页仅作为历史记录保留。
This openldap was the LDAP backend for the retired Keycloak unified login, which now runs on **Casdoor**; kept for reference only.
```
## 初始化
由 `gen-env.sh` 生成 `openldap.yaml`，用于 keycloak 的 unified-login。

- 初始化数据来自 `conf/ldap/`：运行 `copy.sh` 后，手动修改 `bootstrap.ldif` 中的域名等信息。
- 初始化参数在 `templates/.env.openldap` 中，例如 `LDAP_INIT_ORG_DN` / `LDAP_INIT_ORG_NAME`，需要手动改成真实值。
