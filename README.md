# Skill Router 2.0

**让 AI 自己找到合适的 Skills。**

当前版本 **v2.0**

Skill Router 是一个轻量级、跨平台的 AI 技能导航器，帮助你解决安装了很多 Skills，却不知道该用哪个的问题。它能够根据任务选择已有技能、组合多个技能，并在缺少所需能力时寻找新的技能。

## 核心功能

| 功能 | 有什么用 |
| --- | --- |
| 自动识别环境 | 根据当前使用的 AI 工具查找技能 |
| 本机技能优先 | 已安装合适的技能时，直接使用 |
| 联网寻找技能 | 本机缺少相关能力时，寻找适合任务的新技能 |
| 安装前确认 | 给出技能名称、用途和链接，由你决定是否安装 |
| 多技能协作 | 把复杂任务拆成几步，选择合适的技能依次完成 |
| 智能去重 | 避免重复调用功能相近的技能 |
| 轻量匹配 | 简单问题直接处理，减少不必要的 Token 消耗 |

## 版本更新记录

### v2.0 — 跨平台与新技能发现

相较 v1.0，本次更新增加并改善了以下功能。

- 支持识别不同 AI 运行环境，按各平台的技能清单、安装目录和调用方式匹配技能。
- 本机缺少相关技能时，可以联网查找合适的技能，并提供可访问的来源链接。
- 用简单直白的语言说明新技能能做什么，询问用户是否需要安装。
- 得到用户同意后，才部署并验证新技能，然后继续完成任务。
- 简单问题采用轻量匹配，减少不必要的目录扫描和上下文消耗。
- 保留 v1.0 的任务拆解、多技能协作、动态调整和去重功能。

### v1.0 — 初始稳定版

面向 Codex 的技能导航器，支持动态识别本机已安装技能、按任务匹配、组合执行、避免重复调用以及主动调用模式。

## 怎么使用

在 Codex 中输入 `$skill-router`，加上你想完成的任务即可。其他平台可通过其技能选择器或支持的斜杠命令调用。

```text
$skill-router 帮我评估这个科研选题。
$skill-router 帮我检查并修复项目代码。
$skill-router 帮我设计一个电路图。
$skill-router 润色论文，并输出可编辑的 Word 文档。
```

你无需记住每个技能的名字。导航器会根据任务告诉你使用了什么技能，以及它能帮你做什么。

## 工作流程

```mermaid
flowchart TD
    A[描述任务] --> B[检查当前 AI 和已安装技能]
    B --> C{已有合适技能?}
    C -->|有| D[选择并执行合适技能]
    C -->|缺少所需能力| E[联网寻找新技能]
    C -->|无需专门技能| F[直接完成任务]
    E --> G[给出名称、用途和链接]
    G --> H{是否安装?}
    H -->|同意| I[安装并验证技能]
    I --> D
    H -->|暂不安装| F
    D --> J[检查结果并交付]
    F --> J
```

### 已有技能

> 帮我润色英文科研段落，再生成 Word 文档。

Skill Router 可以组合论文润色技能与 Word 文档技能，先处理英文，再生成文件。

### 缺少技能

> 帮我设计一个电路图。

可能收到这样的推荐：

- **技能** `circuit-diagram`
- **用途** 根据描述绘制电路原理图，并导出图片。
- **链接** [GitHub 仓库](https://github.com/bonanyan/circuit-diagram)
- **安装要求** Python 和 SchemDraw。

> 你需要安装这个技能吗？

确认后，导航器才会根据当前 AI 平台的安装方式进行部署。

## 支持的 AI 平台

Skill Router 基于 [Agent Skills 开放标准](https://agentskills.io)，针对以下平台提供发现与调用规则。

| 平台 | 常用全局技能目录或发现方式 |
| --- | --- |
| Codex | `~/.codex/skills/` |
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Grok Build | 原生技能清单及兼容技能目录 |
| GitHub Copilot | `~/.copilot/skills/` |
| DeepSeek Harness | `~/.dsh/skills/` |
| WorkBuddy / CodeBuddy | `~/.codebuddy/skills/` 或平台技能管理器 |
| 豆包 Agent | 平台提供的技能清单和导入机制 |
| 其他兼容平台 | 平台原生技能发现方式 |

Codex 已完成本机验证。其他平台的规则依据公开文档适配，实际可用能力取决于平台版本、安装状态和权限。Antigravity 等支持 Agent Skills 的工具也可尝试使用通用发现机制。

## 安装

```bash
git clone https://github.com/fenglingyyo/skill-router.git
```

将 `SKILL.md` 放到对应平台的 `skill-router` 技能文件夹。Codex 用户同时复制 `agents/openai.yaml`。

例如，Windows 的 Codex 安装位置通常为：

```text
%USERPROFILE%\.codex\skills\skill-router\
├── SKILL.md
└── agents/
    └── openai.yaml
```

安装后新建对话，通过 `$skill-router` 主动调用。其他平台使用各自的技能调用方式。

## 调用和安装策略

- Skill Router 默认采用主动调用模式，普通问答可直接交给 AI 处理。
- 本机已有合适技能时，优先使用已有技能。
- 仅在确实需要额外技能时查找外部来源。
- 推荐新技能时尽量用简单、直白的语言说明用途。
- 下载、安装、启用新技能之前，需要得到用户明确同意。
- 新安装的技能在后续调用时会重新发现，无需维护固定技能清单。

## 仓库结构

```text
skill-router/
├── SKILL.md            # 核心匹配、搜索和执行规则
├── agents/
│   └── openai.yaml     # Codex 界面与调用配置
└── README.md
```

## 更新

更新仓库后，将新版 `SKILL.md` 同步到已安装的技能目录。Skill Router 每次运行时都会根据当前环境重新识别可用技能。

---

**一个入口，让不同的 Skills 一起帮你完成任务。**
