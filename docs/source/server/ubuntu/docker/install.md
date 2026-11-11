<!-- synced from ossmedia wiki page "Docker/安装" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# 安装

Docker 的安装流程，仅作简便查询之用

## ubuntu

删除冲突的包

```{code-block} bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

添加APT源

```{code-block} bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo HTTPS_PROXY=$https_proxy curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

安装

```{code-block} bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## CUDA

```{code-block} bash
sudo apt install cuda-toolkit
sudo nvidia-ctk runtime configure --runtime=docker

https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
```
