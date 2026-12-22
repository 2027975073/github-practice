# github-practice

我的第一个 GitHub 练习仓库 🎉（跟着视频实操：克隆 → 提交 → 推送 → 分支 → Pull Request）

## 我在这个仓库里练了什么

- [x] 用 SSH 克隆仓库：`git clone git@github.com:2027975073/github-practice.git`
- [x] 写文件、暂存、提交：`git add .` → `git commit -m "..."`
- [x] 首次推送：`git push -u origin main`
- [x] 新建分支开发：`git switch -c feature/...`
- [x] 推送分支并发起 Pull Request
- [x] 合并 PR 后更新本地 main：`git switch main` → `git pull`

## 常用命令速查

| 作用 | 命令 |
| --- | --- |
| 查看状态 | `git status` |
| 查看提交历史 | `git log --oneline --graph --all` |
| 查看远端 | `git remote -v` |
| 新建并切换分支 | `git switch -c 分支名` |
| 切换回主干 | `git switch main` |
| 拉取更新 | `git pull` |
| 推送分支 | `git push -u origin 分支名` |

## 配置备忘（本机已配置）

```ini
[user]
    name = 2027975073
    email = 205433835+2027975073@users.noreply.github.com
[init]
    defaultBranch = main
[core]
    quotepath = false
```

SSH 走 443 端口（`~/.ssh/config`）：`github.com` → `ssh.github.com:443`。

## 更多内容

- [关于这个仓库](about.md)
