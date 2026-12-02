# Git 常用命令速查

> [!tip] 一句话心智模型
> 文件依次流经四个区域：**工作区**（你直接编辑的文件）→ **暂存区**（`git add` 放进来）→ **本地仓库**（`git commit` 提交）→ **远程仓库**（`git push` 上传）。

---

## 0. 名词解释

| 名词 | 含义 |
| --- | --- |
| 仓库（repository） | 被 Git 管理的文件夹，里面有个隐藏的 `.git` 目录 |
| 工作区 | 你看到的文件夹内容，直接编辑的地方 |
| 暂存区（stage/index） | 提交前的"待提交清单" |
| commit | 一次提交，把暂存区内容存成一个版本快照 |
| origin | 远程仓库的默认别名（就是 GitHub 上那个仓库） |
| main | 默认主分支名（以前常叫 master） |
| HEAD | 当前所在的提交/分支指针 |

---

## 1. 首次配置（整台电脑只做一次）

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
git config --global core.quotepath false   # 让中文文件名正常显示，不显示 \344\270\223 这种八进制
```

查看配置：

```bash
git config user.name                 # 单独查用户名
git config user.email                # 单独查邮箱
git config --list --show-origin      # 查全部配置，并显示每条配置写在哪个文件（推荐）
```

> [!warning] 提交前必须配置 `user.name` 和 `user.email`
> 如果没配，`git commit` 会报错 `Author identity unknown`，或自动用系统信息猜测一个身份。用上面的命令确认这两项有值再提交。

---

## 2. 创建 / 获取仓库

```bash
git init              # 在当前文件夹创建一个新仓库
git init -b main      # 创建并直接指定主分支叫 main（推荐）
git clone 仓库地址     # 把 GitHub 上的仓库下载到本地
```

---

## 3. 日常三步曲（最常用）

```bash
git status                    # ① 看看改了哪些文件
git add .                     # ② 把所有改动放进暂存区
git commit -m "本次改动说明"   # ③ 提交成一个版本
git push                      # ④ 上传到 GitHub
```

`git add` 的几种写法：

```bash
git add 文件名              # 只加某个文件
git add 文件夹/             # 加某个文件夹
git add .                   # 加当前目录所有改动
git add -u                  # 只加已跟踪文件的改动（不含新文件）
```

---

## 4. 查看状态与历史

```bash
git status                  # 当前状态：哪些改了、哪些已暂存
git log                     # 完整提交历史
git log --oneline           # 简洁版历史，一行一个版本
git diff                    # 查看还没暂存的具体改动内容
git diff --staged           # 查看已暂存但还没提交的改动
git remote -v               # 查看关联的远程仓库地址
```

---

## 5. 远程仓库

```bash
# 关联远程仓库（本地仓库第一次连 GitHub 时）
git remote add origin git@github.com:用户名/仓库名.git

# 改远程地址（比如 HTTPS 换成 SSH，或原先写错了）
git remote set-url origin git@github.com:用户名/仓库名.git

# 删除远程关联
git remote remove origin

# 首次推送并建立追踪关系（之后就能直接 git push）
git push -u origin main

# 以后每次推送（前提：上面用过 -u）
git push

# 完整写法：明确推送到 origin 的 main 分支（任何时候都有效）
git push origin main

# 拉取远程最新内容到本地
git pull
```

> [!info] `git push` 和 `git push origin main` 的区别
> - `git push origin main`：明确指定目标，**不依赖配置，始终可用**。
> - `git push`：依赖当前分支的 **upstream（上游追踪关系）**。之前用 `git push -u origin main` 建立过关联就能直接简写；没设过会报错。
> - 一句话：`origin main` 是"把信息说全"，`git push` 是"用之前记住的设定"。

---

## 6. 撤销与回退

```bash
# 把文件从暂存区拿出来（取消 git add），文件本身还在
git restore --staged 文件名          # 新版 Git
git reset HEAD 文件名                # 旧版写法，效果相同

# 全部取消暂存
git restore --staged .
git reset

# 丢弃工作区某个文件的改动，恢复到上次提交的样子（危险：改动会丢失）
git restore 文件名
git checkout -- 文件名               # 旧版写法

# 回退到上一次提交（保留改动）
git reset --soft HEAD~1

# 彻底回退到上一次提交（改动全部丢弃，谨慎！）
git reset --hard HEAD~1
```

> [!warning] `git reset --hard` 会丢弃未提交的改动，且很难找回。执行前先确认真的不需要了。

---

## 7. 分支

### 查看分支（当前 / 本地 / 远程 / 上游）

```bash
git branch --show-current                        # 只看当前在哪个分支
git branch                                       # 列出本地分支，* 号标出当前分支
git branch -vv                                   # 本地分支 + 各自对应的上游远程分支 + 最新提交
git branch -r                                    # 只看远程分支（origin/xxx 形式）
git branch -a                                    # 本地 + 远程所有分支
git rev-parse --abbrev-ref --symbolic-full-name @{u}   # 查当前分支对应的上游远程分支
```

> [!info] 分支名的三种写法
> - `main`：本地分支
> - `origin/main`：远程分支（本地的远程跟踪副本）
> - `origin/HEAD -> origin/main`：远程仓库的默认分支指向

### 创建 / 切换 / 合并 / 删除

```bash
git branch 分支名            # 新建分支
git checkout -b 分支名       # 新建并切换到该分支
git switch -c 分支名         # 新版写法，同上
git checkout 分支名          # 切换分支
git switch 分支名            # 新版写法，同上
git merge 分支名             # 把指定分支合并到当前分支
git branch -d 分支名         # 删除分支
```

> [!tip] 远程分支怎么来的
> 远程分支列表来自上次 `git pull` / `git fetch` 时的快照。想刷新成 GitHub 上的最新状态：`git fetch origin`，再看 `git branch -r`。

---

## 8. 忽略文件 `.gitignore`

在仓库根目录建一个 `.gitignore` 文件，写入不想被 Git 跟踪的文件/文件夹，之后 `git add .` 会自动跳过它们。

```gitignore
.DS_Store              # macOS 系统自动生成的文件
.obsidian/plugins/     # Obsidian 插件
.obsidian/workspace.json
*.log                  # 所有日志文件
node_modules/          # 依赖文件夹
```

如果文件已经被 `git add` 过，需要先移除跟踪再改 `.gitignore`：

```bash
git rm --cached 文件名       # 从暂存区移除，但保留本地文件
```

---

## 9. 常见问题排查

| 问题 | 原因 / 解决 |
| --- | --- |
| `error: remote origin already exists.` | origin 已存在。用 `git remote -v` 查看，要改地址用 `git remote set-url origin 新地址` |
| 中文文件名显示成 `\344\270\223...` | 执行 `git config --global core.quotepath false` |
| push 提示需要用户名密码 | GitHub 已不支持密码。用 **Personal Access Token** 当密码，或改用 SSH 密钥 |
| `Permission denied (publickey)` | SSH key 没配置。用 `ssh -T git@github.com` 测试 |
| push 提示分支不匹配（main/master） | 用 `git branch` 看真实分支名，或 `git branch -M main` 统一成 main |
| 文件超过 100MB 被拒 | GitHub 单文件上限 100MB，需用 Git LFS 或移除大文件 |
| 提交信息写错了想改 | 还没 push 时：`git commit --amend -m "新说明"` |

---

## 10. 认证机制：用户身份 vs 密码/密钥

> [!important] 核心认知：Git 本身没有"密码"这个概念
> Git 只在**提交**时用 `user.name` / `user.email` 记录"是谁改的"，这只是个署名，不需要密码验证。真正需要认证的是**和 GitHub 通信**（push / pull 时），靠下面两种方式之一，与你填的署名无关。

### 方式 A：HTTPS（地址形如 `https://github.com/...`）

- GitHub 早已**不支持账号密码**，改用 **Personal Access Token（个人访问令牌）** 代替密码。
- 令牌可保存在 macOS 钥匙串里，由 `credential.helper=osxkeychain` 自动读取，只需输一次。

```bash
git config --get credential.helper   # 查看是否启用了钥匙串（macOS 通常是 osxkeychain）
```

- 想查看已存的令牌：打开「钥匙串访问」App → 搜索 `github.com` → 双击条目 → 勾选"显示密码"（需输入 Mac 开机密码）。

### 方式 B：SSH（地址形如 `git@github.com:...`，推荐）

- 靠**密钥对**认证：私钥留在本地，公钥传到 GitHub。
- 私钥 `~/.ssh/id_ed25519` —— **绝不能查看内容或发给任何人**。
- 公钥 `~/.ssh/id_ed25519.pub` —— 可以公开，就是上传到 GitHub 的那串。

```bash
ssh -T git@github.com              # 测试 SSH 是否配置成功，成功会显示 Hi 用户名!
cat ~/.ssh/id_ed25519.pub          # 查看公钥（可看，用于复制粘贴到 GitHub）
```

### 常见问题

| 现象 | 原因 / 解决 |
| --- | --- |
| push 要你输用户名密码，输 GitHub 密码不对 | HTTPS 方式要用 **Token**，不是账号密码；或改用 SSH |
| `Permission denied (publickey)` | SSH 公钥没加到 GitHub，或本地私钥缺失 |
| 想知道"git 密码"是什么 | 没有这东西。HTTPS 看钥匙串里的 Token；SSH 用密钥，无需密码 |

> [!tip] 你当前的配置
> 远程地址是 `git@github.com:BoyLei/Performance.git`，走的是 **SSH 方式**，密钥已验证可用。所以**不需要任何密码**，直接 push 即可。

---

## 11. 速查表（按场景找命令）

| 我想做的事 | 命令 |
| --- | --- |
| 看现在改了什么 | `git status` |
| 看具体改了哪些内容 | `git diff` |
| 提交所有改动 | `git add .` → `git commit -m "说明"` |
| 上传到 GitHub | `git push` |
| 下载 GitHub 最新内容 | `git pull` |
| 取消刚才的 `git add` | `git restore --staged .` |
| 撤销文件改动 | `git restore 文件名` |
| 看历史版本 | `git log --oneline` |
| 看远程仓库地址 | `git remote -v` |
| 看当前在哪个分支 | `git branch --show-current` |
| 看本地分支 + 对应上游 | `git branch -vv` |
| 看远程分支 | `git branch -r` |
| 看当前分支对应的远程分支 | `git rev-parse --abbrev-ref --symbolic-full-name @{u}` |
| 新建并切换分支 | `git switch -c 分支名` |
| 初次连接远程仓库 | `git remote add origin 地址` → `git push -u origin main` |
| 查当前配置的用户名/邮箱 | `git config user.name` / `git config user.email` |
| 查所有配置及来源 | `git config --list --show-origin` |
| 测试 SSH 认证 | `ssh -T git@github.com` |

---

*整理于 2026-11-27，配合 Obsidian 库使用。*
