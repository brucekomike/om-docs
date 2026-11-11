<!-- synced from ossmedia wiki page "ProxmoxVE" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# system setup

https://mirrors.tuna.tsinghua.edu.cn/help/proxmox/

## 节能

单节点可以关闭以下服务

```{code-block} bash
systemctl stop pve-ha-lrm pve-ha-crm corosync
systemctl disable pve-ha-lrm pve-ha-crm corosync
```

检查cpu能耗模式

```{code-block} bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
echo "powersave" | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

crobtab -e

@reboot echo "powersave" | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor >/dev/null 2>&1

## 8to9

upgrading

```{code-block} bash
apt update
apt dist-upgrade
pveversion
```

```{code-block} bash
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list.d/*.list
```

```{code-block} bash
apt update
apt dist-upgrade
pveversion
```
