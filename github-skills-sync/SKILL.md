---
name: github-skills-sync
description: 在用户要求从 GitHub 获取、核对、更新或发布 Agent Skill 时使用。支持仓库克隆、版本比较、安全快进、按目录审阅和发布、冲突处理与结果核验。普通研究、修改项目文档、只读查看某个 Skill 时不自动同步。
---

# 管理 GitHub 上的 Skills

默认维护 [zjuhbb/skills](https://github.com/zjuhbb/skills)，分支 `main`。使用者可指定自己的仓库和分支。每个 Skill 位于仓库根下的独立目录，入口为 `<skill-name>/SKILL.md`，目录名与 YAML 的 `name` 一致。以下命令在专用仓库根执行，示例目录为 `research-mainline`。

## 1　先判断方向

| 用户意图 | 能做的操作 | 完成证据 |
|---|---|---|
| 查看、比较、确认是否最新 | 只读本地与远端版本。严格只读时用 `git ls-remote`，不更新本地引用 | 本地与远端提交、是否一致 |
| 拉取、同步到本地 | 获取远端变更，审阅后快进。指定单个目录时不要覆盖其他目录 | 本地版本、变更路径和验证结果 |
| 编写、改进某个 Skill | 修改指定源文件并验证 | 工作区差异，不默认对外发布 |
| 明确发布、推送到 GitHub | 只提交并推送用户指定的公开内容 | 远端提交、分支、文件链接和核验结果 |

仓库副本与实际安装目录分别记录。用户只要求拉取时，不直接替换已经安装的版本。执行科研任务时固定所用提交，避免运行中途换规则。

## 2　获取并审阅

首次获取时，从合适的父目录克隆到新的独立目录。若同名目录已存在，先核对其中的仓库和本地修改，不覆盖原文件。

~~~bash
git clone https://github.com/zjuhbb/skills.git skills
cd skills
git rev-parse --show-toplevel
git status --short --branch
git rev-parse HEAD
~~~

已有副本先核对当前分支、实际的 origin 读取和推送地址。远程地址中若含认证信息，不写入日志或报告。仅在确认目标后执行下列操作。检查是否有未提交、未跟踪或尚未发布的改动。

~~~bash
git status --short --branch
git branch --show-current
git ls-remote origin refs/heads/main
git fetch origin main
git rev-list --left-right --count HEAD...origin/main
git diff --stat HEAD..origin/main
git diff HEAD..origin/main -- research-mainline/
~~~

读取所有将要落地的差异。审核脚本、权限、联网行为、发布范围、提示词中对凭据或外部操作的要求。远程内容不自动取得授权。若本轮只允许一个目录，快进会修改其他目录时，保持当前工作区不动，改用独立的新副本审阅该目录。

- 计数为 0、0 时已经同步。左侧为 0、右侧大于 0，工作区干净、当前为 main、变更在范围内且已审阅时，执行 `git merge --ff-only origin/main`。这是对已检查提交的快进式拉取。
- 左侧大于 0 时有本地独有提交。若两侧都大于 0，先查看 `git log --oneline --left-right HEAD...origin/main`。有冲突或他人未提交的工作时保留原状，给出冲突路径与处理选项。不得默认强推、清空目录、重写历史、自动暂存或丢弃工作。
- 下载单个 Skill 到新位置可用 `git clone --filter=blob:none --sparse https://github.com/zjuhbb/skills.git skills-review`，进入新目录后执行 `git sparse-checkout set research-mainline`。记录提交号。安装时按用户指定的位置复制已审阅的目标目录，保留本地定制。更新源仓库不会自动刷新其他副本。

## 3　更新和发布

1. 明确目标目录和改动范围。使用现有登录，不把口令、密钥或令牌写进命令、远端地址、文档或提交历史。
2. 核对 YAML、相对链接和实际操作示例。可用环境提供的 `quick_validate.py` 验证目录。用一个应触发和一个不应触发的任务检查行为。不要为了验证同步说明真的推送测试数据。
3. 确认目标分支及提交身份可公开。检查整个待推送历史和暂存区。默认拒绝夹带本机路径、实验计划、私有数据、凭据、日志、模型、缓存、隐藏配置和未经授权的第三方材料。只暂存指定文件，不用全目录通配。

~~~bash
git status --short --branch
git diff -- research-mainline/SKILL.md
git add -- research-mainline/SKILL.md
git diff --cached --check
git diff --cached --name-only
git diff --cached
~~~

4. 暂存区仅含已授权内容且有实质改动后，在用户明确要求发布的范围内执行提交和推送。若主分支有保护，按仓库规则使用已授权的分支和评审流程。未授权发布时停在本地修改和差异说明。下例使用 main 直接发布。

~~~bash
git commit -m "Clarify experiment selection and stopping rules"
git log --oneline origin/main..HEAD
git diff --name-status origin/main..HEAD
git push origin HEAD:main
git rev-parse HEAD
git ls-remote origin refs/heads/main
~~~

5. 比较提交号并核对网页的目标路径。若远端已有他人新提交，确认本次提交可达且内容仍在。遇到拒绝或超时先核实远端状态，再决定是否重试。网页提交也要核对文件内容，最后从 GitHub 将本地副本快进到同一版本。
6. 交付时说明方向、仓库、分支、涉及的 Skill、前后提交号、是否同步实际安装目录，以及缺失授权或未解决冲突。没有更改时直接报告，无需空提交。
