# githubskills

`githubskills` 是一个面向 Codex / 本地 agent 的 GitHub 推送治理 skill，用来规范建仓、提交、分支、推送、README 和发布流程。

## 功能亮点

- 语义触发：用户说“保存一下”“推上去”“开个仓库”“发版”“合到线上”等同类意思时都能进入 GitHub 治理流程。
- 分级执行：`L0` 只回答流程问题，`L1` 提醒是否需要提交或推送，`L2` 在明确授权后执行建仓、提交、推送、PR、tag 或 release。
- 分支治理：默认按 `test -> pre-release -> main` 推进，避免日常开发直接进入 `main`。
- README 门禁：新建或公开仓库时必须生成或修复 README，支持真实截图、现有图片、Mermaid 图和终端示例。
- 高 star 学习：参考外部 GitHub 仓库时，优先学习同领域高 star 项目的 README 结构和表达方式，但不照搬内容。

## 工作流

```mermaid
flowchart LR
    A["用户表达保存、推送、建仓库、发版等意图"] --> B{"触发等级"}
    B -->|L0| C["只解释 Git / GitHub 流程"]
    B -->|L1| D["提醒是否提交或推送"]
    B -->|L2| E["确认目标仓库、分支、文件和 README 状态"]
    E --> F["提交到 test 或功能分支"]
    F --> G["验证后推进到 pre-release"]
    G --> H["最终发布进入 main"]
```

## 快速安装

克隆到本地 Codex skills 目录：

```bash
git clone https://github.com/zhuy3075-ui/githubskills.git ~/.codex/skills/github-push-governance
```

如果目录已存在，可先备份或手动同步文件：

```bash
cp -R ~/.codex/skills/github-push-governance ~/.codex/skills/github-push-governance.bak
git clone https://github.com/zhuy3075-ui/githubskills.git /tmp/githubskills
rsync -a /tmp/githubskills/ ~/.codex/skills/github-push-governance/
```

安装后重新打开 Codex / 本地 agent 会话，让 skill 索引重新加载。

## 使用方式

自然语言即可触发，例如：

```text
提交一下
推上去
同步到 GitHub
开个仓库
这个功能要不要开分支？
test 改完推哪？
main 是不是用来发包？
```

也可以显式指定：

```text
使用 github-push-governance，帮我把这个项目提交并推送到 GitHub。
```

## 仓库结构

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    └── github-push-checklist.md
```

## 验证

如果本机有 Codex 内置的 `skill-creator` 校验脚本，可运行：

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ~/.codex/skills/github-push-governance
```

也可以做基础结构检查：

```bash
test -f SKILL.md
test -f README.md
test -f references/github-push-checklist.md
test -f agents/openai.yaml
```

## 安全与边界

- 不自动推送纯问答或只读分析任务。
- 不在用户明确说“不提交”“不推送”“不要建仓库”时执行写操作。
- 不提交 secrets、`.env`、token 缓存、`node_modules`、依赖缓存或无关本地文件。
- 不强推、不覆盖远端历史，除非用户明确接受风险。

## 许可证

当前仓库未声明开源许可证。复用、分发或商用前请先确认授权边界。
