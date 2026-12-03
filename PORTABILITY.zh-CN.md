# Harness 适配指南

[English](PORTABILITY.md) | **简体中文**

这个仓库不是 OpenCode 专用插件，而是一个 **Agent Skill**：英文版核心文件是 `SKILL.md`，中文版是 `SKILL.zh-CN.md`，都遵循开放的 [Agent Skills](https://agentskills.io) 标准。只要 harness 支持这个标准，同一份 `SKILL.md` 就可以直接使用；不支持 skills 的 harness 使用 `AGENTS.md` / `GEMINI.md` / `CONVENTIONS.md` 作为降级方案。

> 路径会随 harness 版本变化。下表基于 2026-12 的官方文档/兼容矩阵整理；安装前建议对照你的 harness 文档确认一次。

## 最省事：用 skills CLI 自动安装

需要 Node.js 22.20+。在项目目录运行：

```bash
# 自动检测已安装的 harness，按提示选择
npx skills add guoyunfeifeifei/browser-3d-game-skill

# 只装到 Claude Code
npx skills add guoyunfeifeifei/browser-3d-game-skill -a claude-code

# 装到所有项目（global）
npx skills add guoyunfeifeifei/browser-3d-game-skill -g

# 仓库只有一个 skill，也可以显式指定
npx skills add guoyunfeifeifei/browser-3d-game-skill --skill browser-3d-game
```

该 CLI 支持 OpenCode、Claude Code、Codex、Cursor、Gemini CLI、Windsurf、Cline、Roo Code、Continue、GitHub Copilot、Kiro、Junie、Trae、Warp、Goose、OpenHands、Kilo Code、Augment、Qwen Code、Zed 等 80+ 个 harness，具体以 [supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) 为准。

> 中文用户：`npx skills add` 安装的是英文 `SKILL.md`。如果希望 agent 使用中文技能，安装后把 `SKILL.zh-CN.md` 复制为 `SKILL.md`，并把 `references/bfcm-skate-2026-case-study.zh-CN.md` 复制为 `references/bfcm-skate-2026-case-study.md`。

> 已验证：本仓库可用 `npx skills add ... -a universal` 和 `-a claude-code` 分别安装到 `.agents/skills/` 与 `.claude/skills/`。

## 手动安装

把整个仓库复制/克隆为技能目录，目录名建议用 `browser-3d-game`：

```bash
# 项目级通用位置（很多 harness 都会读）
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git .agents/skills/browser-3d-game

# OpenCode 全局
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.config/opencode/skills/browser-3d-game

# Claude Code 全局
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.claude/skills/browser-3d-game
```

Windows 下把 `~` 换成 `$env:USERPROFILE`。

## 主流 harness 路径

| Harness | 项目级目录 | 全局目录 | 备注 |
|---|---|---|---|
| 通用 / Amp / Replit / Universal | `.agents/skills/` | `~/.config/agents/skills/` 或 `~/.agents/skills/` | 最通用的跨 agent 位置 |
| OpenCode | `.opencode/skills/` 或 `.agents/skills/` | `~/.config/opencode/skills/` | 也兼容 `.claude/skills`、`.agents/skills` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | Agent Skills 标准的主要推动者 |
| Codex CLI | `.agents/skills/` 或 `.codex/skills/` | `~/.agents/skills/` 或 `~/.codex/skills/` | 也读 `AGENTS.md` |
| Gemini CLI | `.agents/skills/` 或 `.gemini/skills/` | `~/.gemini/skills/` | 支持 Agent Skills；也读 `GEMINI.md` |
| Cursor | `.agents/skills/` 或 `.cursor/skills/` | `~/.cursor/skills/` | 也兼容 `.claude/skills`、`.codex/skills` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` | 也读 `AGENTS.md` |
| Cline | `.cline/skills/` | `~/.cline/skills/` | 也兼容 `.claude/skills` |
| Roo Code | `.roo/skills/` | `~/.roo/skills/` | 也读 `.agents/skills` |
| Continue | `.continue/skills/` | `~/.continue/skills/` | Agent Skills 支持 |
| GitHub Copilot | `.agents/skills/` 或 `.github/skills/` | `~/.copilot/skills/` | 也读 `.claude/skills` |
| Kiro | `.kiro/skills/` | `~/.kiro/skills/` | 也读 `.agents/skills` |
| Junie | `.junie/skills/` | `~/.junie/skills/` | 也读 `.agents/skills` |
| Trae | `.trae/skills/` | `~/.trae/skills/` | Agent Skills 支持 |
| Warp | `.agents/skills/` 或 `.warp/skills/` | `~/.agents/skills/` | 也读 `.claude/skills`、`.codex/skills` |
| Goose | `.goose/skills/` | `~/.config/goose/skills/` | 也读 `.agents/skills` |
| OpenHands | `.openhands/skills/` | `~/.openhands/skills/` | 也读 `.agents/skills` |
| Kilo Code | `.agents/skills/` | `~/.kilo/skills/` | Agent Skills 支持 |
| Augment | `.augment/skills/` | `~/.augment/skills/` | Agent Skills 支持 |
| Qwen Code | `.qwen/skills/` | `~/.qwen/skills/` | 也读 `.agents/skills` |
| Zed | `.agents/skills/` | `~/.agents/skills/` | Agent Skills 支持 |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` | Gemini 生态 |
| Factory / Droid | `.agents/skills/` | `~/.factory/skills/` | Agent Skills 支持 |
| Devin | `.devin/skills/` | `~/.config/devin/skills/` | 也兼容 `.windsurf/skills` |
| CodeBuddy | `.codebuddy/skills/` | `~/.codebuddy/skills/` | Agent Skills 支持 |
| Qoder | `.qoder/skills/` | `~/.qoder/skills/` | Agent Skills 支持 |
| Tabnine CLI | `.tabnine/agent/skills/` | `~/.tabnine/agent/skills/` | Agent Skills 支持 |
| Rovo Dev | `.rovodev/skills/` | `~/.rovodev/skills/` | Agent Skills 支持 |
| Aider | — | — | 无原生 skills；见下方 `CONVENTIONS.md` |
| Amazon Q | `.amazonq/rules/` | — | 规则降级；见下方说明 |

## 不支持 skills 的 harness

### Aider

Aider 没有原生 Agent Skills 加载器，但可以把 `SKILL.md` 作为只读上下文：

```bash
aider --read SKILL.md
```

或在项目的 `.aider.conf.yml` 中：

```yaml
read:
  - path/to/browser-3d-game-skill/SKILL.md
```

仓库根目录的 `CONVENTIONS.md` 也提供了同样的说明和精简规则。

### Amazon Q

把 `AGENTS.md` 复制为 `.amazonq/rules/browser-3d-game.md`，同时把完整技能放在 `.agents/skills/browser-3d-game/`，规则文件会指向完整技能。Amazon Q 的规则是 always-on 的，所以建议用 `AGENTS.md` 的精简版，不要直接放整份 `SKILL.md`。

### 只读 `AGENTS.md` / `GEMINI.md` 的 harness

- `AGENTS.md`：适用于 Codex、Cursor、Windsurf、Devin、OpenHands、Amp、Factory 等。复制到项目根目录，并保留 `.agents/skills/browser-3d-game/`。
- `GEMINI.md`：适用于不支持 skills 的旧版 Gemini CLI。优先使用 `.agents/skills/` 或 `~/.gemini/skills/`；旧版再读 `GEMINI.md`。

## 验证安装

```bash
# 文件存在
ls .agents/skills/browser-3d-game/SKILL.md

# 在 harness 中显式调用（如果支持 slash/mention）
/browser-3d-game
# 或
$browser-3d-game
```

然后问：

> 用 browser-3d-game 技能，帮我规划一个 20MB 以内的浏览器 3D 滑板游戏。

如果能返回“约束 → 范围 → 技术栈 → 手感原型 → 美术 → 关卡 → 性能 → 发布”的结构，说明加载成功。

## 兼容性说明

- `SKILL.md` 只使用 `name`、`description`、`license` 三个 frontmatter 字段，避免依赖某个 harness 的扩展字段。
- 核心指令不包含 OpenCode/Claude/Codex 等专有命令；安装路径和调用方式放在本文档与 README 中。
- 支持文件使用相对路径 `references/bfcm-skate-2026-case-study.md`，只要整个技能目录被复制，引用就不会断。
- 某些 harness 对 `SKILL.md` 有行数/token 建议；本技能约 13KB，按需加载，不会在无关任务中占用上下文。

## 来源

- Agent Skills 标准：https://agentskills.io
- Agent Skills 规范：https://agentskills.io/specification
- skills CLI：https://github.com/vercel-labs/skills
- 支持 agent 与路径矩阵：https://github.com/vercel-labs/skills/blob/main/docs/agents.md
- OpenCode Skills：https://opencode.ai/docs/skills
- Claude Code Skills：https://code.claude.com/docs/en/skills
- Codex Skills：https://developers.openai.com/codex/skills
- Gemini CLI Skills：https://geminicli.com/docs/cli/using-agent-skills/
- Cursor Skills：https://cursor.com/docs/skills
- Windsurf Skills：https://docs.windsurf.com/windsurf/cascade/skills
- Cline Skills：https://docs.cline.bot/customization/skills
- Roo Code Skills：https://docs.roocode.com/features/skills
- GitHub Copilot Agent Skills：https://docs.github.com/en/copilot/concepts/agents/about-agent-skills
- Kiro Skills：https://kiro.dev/docs/skills/
- Junie Skills：https://junie.jetbrains.com/docs/agent-skills.html
- Trae Skills：https://docs.trae.ai/ide/skills
- Warp Skills：https://docs.warp.dev/agents/capabilities/skills/
- Goose Skills：https://goose-docs.ai/docs/guides/context-engineering/using-skills/
- OpenHands Skills：https://docs.openhands.dev/overview/skills
- Kilo Code Skills：https://kilo.ai/docs/customize/skills
- Augment Skills：https://docs.augmentcode.com/cli/skills
- Qwen Code Skills：https://qwenlm.github.io/qwen-code-docs/en/users/features/skills
- Zed Skills：https://zed.dev/docs/ai/skills
