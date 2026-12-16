# Agent Skills

一个集中维护、按需使用的 Agent Skill 仓库。每个目录都包含可独立阅读的 `SKILL.md`。

| Skill | 适用任务 |
|---|---|
| [research-mainline](research-mainline/SKILL.md) | 编写研究计划、设计方法和实验规程，控制预实验预算，执行可复现比较并交接结果 |
| [robot-agent-design](robot-agent-design/SKILL.md) | 把机器人需求拆成端云职责、工具与数据契约，设计多轮规划、条件查询、确认和执行回执 |
| [robot-voice-design](robot-voice-design/SKILL.md) | 设计唤醒、断句、播报中插话与带屏办理流程，排查误打断、吞句和语音延迟 |
| [github-skills-sync](github-skills-sync/SKILL.md) | 从 GitHub 拉取或更新 Skill，审阅差异、处理冲突、发布和核对版本 |

## 使用

```bash
git clone https://github.com/zjuhbb/skills.git
cd skills
```

可以让 Agent 直接读取目标目录的 `SKILL.md`。需要安装时只复制经审阅的目标目录到对应客户端的 Skill 目录，保留已有定制。正在运行的研究建议记录并固定所用提交。

两份机器人技能可独立使用。设计完整交互时可以一起调用，例如“请用 `$robot-agent-design` 和 `$robot-voice-design` 设计一个能在播报中修改时段的预约助手，说明语音和触屏同时确认、提交后断网时如何处理与验证。”

## 更新

在干净的 `main` 分支上先获取并审阅差异，确认改动范围后再快进。

```bash
git status --short --branch
git fetch origin main
git diff HEAD..origin/main
git merge --ff-only origin/main
```

添加新技能时创建 `<skill-name>/SKILL.md`，填写名称和触发场景，再更新上表。发布前确认只包含可公开复用的内容。详细流程见 [GitHub 同步指南](github-skills-sync/SKILL.md)。
