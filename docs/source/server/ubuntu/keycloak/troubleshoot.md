# 疑难解答

```{warning}
**Deprecated — 已弃用.** 统一登录（unified login）现已改用 **Casdoor**，本页仅作为历史记录保留。
Unified login now runs on **Casdoor**; this page is kept for reference only.
```

## fronturl 改乱了
```
./bin/kcadm.sh update realms/master -s attributes.frontendUrl="https://<baseurl>/" --user admin --server "http://127.0.0.1:8080" --realm master
```