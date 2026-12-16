# Agent Skills

一个集中维护、按需使用的 Agent Skill 仓库。每个目录都包含可独立阅读的 `SKILL.md`。

| Skill | 适用任务 |
|---|---|
| [research-mainline](research-mainline/SKILL.md) | 编写研究计划、设计方法和实验规程，控制预实验预算，执行可复现比较并交接结果 |
| [github-skills-sync](github-skills-sync/SKILL.md) | 从 GitHub 拉取或更新 Skill，审阅差异、处理冲突、发布和核对版本 |

## 使用

```bash
git clone https://github.com/zjuhbb/skills.git
cd skills
```

可以让 Agent 直接读取目标目录的 `SKILL.md`。需要安装时只复制经审阅的目标目录到对应客户端的 Skill 目录，保留已有定制。正在运行的研究建议记录并固定所用提交。

## 更新

在干净的 `main` 分支上先获取并审阅差异，确认改动范围后再快进。

```bash
git status --short --branch
git fetch origin main
git diff HEAD..origin/main
git merge --ff-only origin/main
```

添加新技能时创建 `<skill-name>/SKILL.md`，填写名称和触发场景，再更新上表。发布前确认只包含可公开复用的内容。详细流程见 [GitHub 同步指南](github-skills-sync/SKILL.md)。
