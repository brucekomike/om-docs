# config

```{warning}
**Deprecated — 已弃用.** 统一登录（unified login）现已改用 **Casdoor**，本页仅作为历史记录保留。
Unified login now runs on **Casdoor**; this page is kept for reference only.

以下 LDAP 联邦配置属于旧方案。
The LDAP federation setup below belongs to that retired scheme.
```

## ldap federation
main config
- ldap://127.0.0.1:389
- ou=users,dc=_,dc=_
- WRITABLE

group config
1. add mapper
2. 选择 group-ldap-mapper
3. ou=groups,dc=_,dc=_
4. `User Group Retrieve Stratagy` => `GET_GROUP_`
5. `Member-Of LDAP Attr` => `memberOf`