# Skill Router

Codex 全局技能导航器。根据当前任务动态发现并选择已安装的 Skills，在复杂任务中组合互补的工作流程，帮助用户减少手动查找技能的时间。

## 核心功能

| 功能 | 说明 |
| --- | --- |
| 动态发现 | 每次调用时检查当前技能清单、安装来源及可用状态，新安装的技能无需手动登记 |
| 能力匹配 | 根据技能的实际用途、适用范围、输入与输出选择最合适的技能 |
| 任务拆解 | 将复杂任务拆分为有明确目标的子任务，按需匹配互补技能 |
| 多技能协作 | 按依赖顺序执行工作流程，传递中间结果，并根据执行结果动态调整后续调用 |
| 去重与冲突检查 | 识别重名、功能重叠及适用范围冲突的技能，选择与当前任务最匹配的工作流程 |
| 结果透明 | 说明所用技能及其贡献，区分已执行、候选和需要手动调用的技能 |

## 使用方法

在 Codex 对话中输入 `$skill-router`，随后描述你的任务。

```text
$skill-router 帮我评估这个科研选题，分析创新性和可行性。
$skill-router 帮我定位并修复代码中的错误，检查修改后的实现。
$skill-router 润色这段英文科研文本，并生成可编辑的 Word 文档。
$skill-router 列出我安装的技能，按来源整理并用中文说明用途。
```

导航器会按照任务目标、技能能力和执行成本进行匹配。单个技能能够完整覆盖任务时会优先使用它。需要多种独立能力时，将按照合理的顺序组合技能。简单问题也可以由 Codex 直接完成。

## 安装

将仓库克隆到本地后，把 `SKILL.md` 和 `agents/openai.yaml` 复制到 Codex 用户级技能目录中的 `skill-router` 文件夹。

Windows PowerShell 示例：

```powershell
git clone https://github.com/fenglingyyo/skill-router.git
Set-Location skill-router

$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
$skillDir = Join-Path $codexDir 'skills/skill-router'
New-Item -ItemType Directory -Path (Join-Path $skillDir 'agents') -Force | Out-Null
Copy-Item -LiteralPath '.\SKILL.md' -Destination (Join-Path $skillDir 'SKILL.md')
Copy-Item -LiteralPath '.\agents\openai.yaml' -Destination (Join-Path $skillDir 'agents/openai.yaml')
```

当前仓库为私有仓库，克隆需要拥有访问权限的 GitHub 账号。安装完成后，新建 Codex 对话并使用 `$skill-router` 即可。

## 调用策略

`agents/openai.yaml` 将导航器配置为显式调用模式。普通提问遵循 Codex 自身的技能调用策略，输入 `$skill-router` 才会启动导航流程。

如需让额外安装的第三方 Skills 也仅在主动请求或通过导航器时调用，可在 Codex 用户级 `AGENTS.md` 中加入以下偏好配置。

```markdown
- Codex built-in, system, and first-party plugin skills may be used automatically.
- User-installed standalone skills and third-party plugin skills require an explicit request or invocation of skill-router.
- When skill-router is explicitly invoked, select suitable installed skills while respecting their invocation policies and permissions.
```

## 仓库结构

```text
skill-router/
├── SKILL.md           # 技能发现、匹配、组合及执行规则
├── agents/
│   └── openai.yaml    # 界面描述和显式调用策略
└── README.md
```

## 更新与管理

在已完成 GitHub 认证的克隆仓库中，可使用 `git pull` 获取最新版本，再将两个技能文件同步到 Codex 用户级技能目录。后续调整导航规则主要编辑 `SKILL.md`，调用策略在 `agents/openai.yaml` 中维护。

新增、升级或卸载其他 Skills 时，导航器会在下次调用时根据当前可用技能重新匹配，无需随之修改 Skill Router。

## 使用边界

Skill Router 尊重各技能的调用权限及前置条件。遇到只有手动调用的技能、缺少专业技能或研究参数不完整的任务，会提供适用的替代流程或指出具体所需信息，并尽可能继续完成已明确的任务。
