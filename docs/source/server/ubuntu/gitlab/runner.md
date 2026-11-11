<!-- synced from ossmedia wiki page "Gitlab/runner" on 2026-10-19 by wiki-editor/sync-wiki.py; om-docs git history holds the previous version -->
# runner

runner setups

## ubuntu

currently 24.04

### installation(offical)

```{code-block} bash
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install gitlab-runner
```

### installation(mirror)

```{code-block} bash
sudo su
curl -L https://packages.gitlab.com/runner/gitlab-runner/gpgkey | gpg --dearmor -o /usr/share/keyrings/gitlab-runner.gpg
echo "deb [signed-by=/usr/share/keyrings/gitlab-runner.gpg] https://mirrors.tuna.tsinghua.edu.cn/gitlab-runner/ubuntu noble main" > /etc/apt/sources.list.d/runner.list
apt update
apt install gitlab-runner
```

### registeration

https://docs.gitlab.com/runner/register/

大部分只要根据gitlab内新建runner的操作就行了，记得用root运行

### post installation

```{code-block} bash
apt install build-essential python3-venv git 
```


## fix

failed to prepare shell

```{code-block} bash
rm /home/gitlab-runner/.bash_logout
```
