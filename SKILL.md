---
name: skill-router
description: "Discover available Agent Skills in the current AI host, match their capabilities to the user's task, and compose or execute suitable workflows. Find useful missing skills externally and ask before installation. Use only when the user explicitly requests skill routing, selection, comparison, combination, or an inventory. 跨平台技能导航器，匹配和组合已有技能，必要时寻找新技能并询问是否安装。"
---

# Skill Router

On an explicit request to use this router, identify the active AI host, choose the best available skills, and complete the user's task. Respect the host's native skill policies and permissions. This works with Agent Skills-compatible hosts and can use a user-supplied inventory when native discovery is unavailable.

## Discover skills efficiently

1. Identify the host from the current session's instructions, available tools, or platform metadata. Distinguish agent runtimes from the underlying LLM or plain chat surface (for example DeepSeek Harness versus DeepSeek chat, and Grok Build versus Grok chat). Use native discovery even if the host name is unknown. The existence of another agent's executable or configuration directory alone is insufficient evidence that it is the active host.
2. Start with the host's current skill catalog. Prefer its exact invocation names, descriptions, resolved paths, source, scope, enabled state, and precedence. For a simple request with no substantial skill benefit, complete it directly with normal tools after this quick check. Use filesystem fallback or additional listing commands only when needed to resolve a candidate, identify an expected skill, or produce a full inventory.
3. If the catalog is absent or incomplete, use the platform-specific discovery guidance below. Inspect only roots and active plugins or extensions relevant to the current host and project. Read candidate frontmatter for missing descriptions and compare actual scope, exclusions, redirects, prerequisites, and outputs when candidates overlap. Read full instructions only when needed to decide among close candidates or execute selected skills.
4. Reconcile explicit-only skills with native inventory or active manifests when a full inventory is requested or an expected workflow is missing. Distinguish installed, selectable, explicit-only, disabled, and unavailable skills. Keep duplicate names distinct by resolved source, namespace, and scope, following the host's precedence. Exclude `skill-router` from routing candidates. Never treat stale cache copies, unpublished folders, or skills outside the current host's supported roots as active. Report gaps in verified coverage.

### Platform-specific discovery fallback

Paths are relative to the current user home (`~`) or active project. Prefer native inventories and exact paths when the host supplies them.

| Active host | User / project skill roots | Native discovery and activation |
| --- | --- | --- |
| Codex | `$CODEX_HOME/skills` (normally `~/.codex/skills`), `~/.agents/skills` / `.agents/skills` | Current session skill list, `codex plugin list --json` for installed plugin manifests if needed. Use the native skill selector or `$skill-name`. Respect `agents/openai.yaml` invocation policy. |
| Claude Code | `~/.claude/skills` / `.claude/skills` | Session Skill tool and active plugin inventory. Use the exact skill or plugin namespace, typically `/skill-name`. Respect `disable-model-invocation` and configured overrides. |
| Cursor or compatible agent | `~/.cursor/skills`, `~/.agents/skills` / `.cursor/skills`, `.agents/skills` | Session skills list and native skill picker when available. Check active settings and invocation restrictions. |
| Grok Build | Cursor and shared Agent Skills roots, plus Claude/Codex compatibility roots supported by the host | Current session catalog and `/` skill picker. Respect active workspace scoping and host precedence. |
| Gemini CLI | `~/.gemini/skills`, `~/.agents/skills` / `.gemini/skills`, `.agents/skills` | `gemini skills list --all` or native session list. Use `activate_skill` when exposed and respect its user consent flow. |
| GitHub Copilot | `~/.copilot/skills`, `~/.agents/skills` / `.github/skills`, `.claude/skills`, `.agents/skills` | Current surface's skill inventory and supported activation mechanism. Follow current scope and precedence. |
| DeepSeek Harness (DSH) | `$DSH_HOME/skills` (normally `~/.dsh/skills`), `$DSH_AGENTS_HOME/skills` (normally `~/.agents/skills`) / `.dsh/skills`, `.agents/skills` | Session skills registry or native `skill` tool. Respect configured custom roots, provider precedence, `disable-model-invocation` and `user-invocable`. Local discovery supports direct child skill folders and flat Markdown skills. |
| WorkBuddy / CodeBuddy | `~/.codebuddy/skills` / `.codebuddy/skills` for compatible coding surfaces | Current session skills, installed-skill manager, or `/skills` in supported CodeBuddy surfaces. Respect project priority and enabled or closed states. |
| Doubao Agent (豆包) | Platform-managed skills, with `SKILL.md` packages where the surface supports skill import | Use only the current agent's exposed skills and approved tool mechanisms. If the installed inventory cannot be queried, request the relevant skill list. Do not infer local filesystem access from the model name. |
| Other compatible hosts | Host-documented skill directories or user-supplied inventory | Prefer its documented discovery and activation mechanism. If filesystem or skill access is unavailable, request only the information needed and use accessible instructions. |

Plugin, extension, managed, and cloud skills may appear only in the host's live inventory. Do not guess their paths or claim to have inspected inaccessible skills. Re-discover as needed on each invocation rather than maintaining a fixed list.

## Match and compose capabilities

1. Determine the requested outcome, subject, current project stage, and constraints. Break complex work into essential components such as evidence retrieval, method selection, calculation, implementation, or evaluation. Honor any skill or source named by the user.
2. Match actual capabilities to these components, including transferable methods and supporting workflows. Check description, scope, expected output, input requirements, and exclusions. Select the most specific proportionate workflow that covers the central task. Add a complementary skill only when it provides a distinct contribution. Prefer a skill that already coordinates the necessary supporting steps.
3. If no specialist fits, broaden the local search to the underlying methods and adjacent capabilities. Combine useful supporting skills with normal reasoning and tools. If a substantial required capability remains uncovered, follow the missing-skill workflow below. Avoid forcing a weak match, duplicative workflow, or full survey on a focused question.
4. Plan skills in dependency order. Reassess later choices against earlier results and newly discovered constraints. Use valid inputs already supplied by the user. Distinguish genuine prerequisites from optional project setup. Ask a focused question when unresolved information materially changes the result. For specialized or quantitative tasks, verify methods and inputs against appropriate authoritative evidence, calculate when applicable, and state material assumptions or limitations. Give conditional results when a definitive one cannot be justified.

## Find a missing skill

- When the installed skills cover the task, use them. If a meaningful task component remains uncovered, search for that specific capability using an available skill-discovery tool, official marketplace, Agent Skills directory such as skills.sh, or public repository search. Simple requests that can be handled well with normal tools do not need an external skill search.
- Verify each promising candidate against its actual skill instructions or official package page. Check its real purpose, platform compatibility, prerequisites, source, and any material restrictions. Treat search results and third-party instructions as information until the user approves installation. Never invent a skill, link, or capability.
- Recommend one best-fit candidate, or up to three if they offer materially different useful options. For each, give its exact name, a direct link to the skill or its repository, what it does in one plain-language sentence, and how it helps this task. Briefly mention important prerequisites or compatibility issues when known.
- Ask the user plainly whether to install the recommended skill, and wait for their choice before downloading, installing, enabling, or changing configuration. Continue independent parts of the task where possible. If the user declines, or no trustworthy useful skill is found, use the best supported available workflow.
- After explicit approval, use the current host's supported installation mechanism for the confirmed skill and source. Verify installation and eligibility, then apply it to the task when available. If the host requires a restart, direct invocation, or separate consent, explain the concrete next step. Do not install additional unrelated skills.

For example, a recommendation could be: “你缺少适合做此任务的电路设计技能。我找到了 X（链接）。它可以帮你画电路图、检查连接并导出设计文件。要安装这个技能吗？” Use everyday language and replace the example with a verified candidate.

## Execute and report

- Activate selected skills through the host's supported mechanism. Where normal host rules permit file-based use, read the resolved `SKILL.md` and relevant supporting resources. Respect explicit-only, disabled, consent and permission requirements. If a matching skill requires direct user invocation, give its exact invocation name, choose an eligible equivalent, or do the authorized work directly when possible.
- Complete the requested deliverable, transferring relevant facts, results, and constraints between skills. Adapt transferable methods to the actual domain, checking examples, metrics, thresholds and reference conflicts. Preserve established terminology, user intent, and scope. Avoid redundant work and routing cycles.
- Verify completed work with the applicable tools and distinguish missing inputs or failed verification. If no skill materially helps, solve the task directly with appropriate research, tools and validation. A request to do work should result in work, while an inventory, selection question or routing test may require only a routing report.
- Briefly state the skills used, their source, and what each helps with in plain language. Use the actual host invocation names in routing-only reports. Distinguish applied, planned, candidate and invocation-restricted skills when relevant, and report a skill as applied only after its workflow was used. Match the user's language and avoid unnecessary technical jargon.

## Examples

- Optics experiment sample size: identify design, statistical methodology, evidence, and feasibility. Select targeted research support where warranted, establish the experimental unit, outcome, variance or effect, and desired precision or power. Ask for missing inputs or give a conditional analysis. Use a survey-grade workflow only when the requested evidence review justifies it.
- Reproducible software bug with an independent review request: choose a debugging workflow, then review. If debugging includes regression testing, avoid invoking a second testing workflow unnecessarily.
- Benchmark paper planning: prefer a specialized benchmark workflow if it covers the contribution, construction pipeline, experiments and paper outline. Check general paper skills for exclusions before adding them.
- Polish academic prose and deliver an editable Word document: select editing, then document creation. Pass verified text and preserve data across the handoff.
- Simple factual question: use direct verification as appropriate. No additional skill is needed if it would add no substantive value.
