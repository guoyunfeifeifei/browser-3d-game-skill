# Harness Compatibility Guide

**English** | [简体中文](PORTABILITY.zh-CN.md)

This repository is not an OpenCode-only plugin. It is an **Agent Skill**: the canonical English skill is `SKILL.md`, the Chinese version is `SKILL.zh-CN.md`, and both follow the open [Agent Skills](https://agentskills.io) standard. Any harness that implements the standard can use the same `SKILL.md`; harnesses without skills use `AGENTS.md` / `GEMINI.md` / `CONVENTIONS.md` as fallbacks.

> Paths change with harness versions. The table below was compiled from official docs and the compatibility matrix in December 2026; check your harness docs before installing.

## Easiest: install with the skills CLI

Requires Node.js 22.20+. Run this in your project:

```bash
# Auto-detect installed harnesses and choose where to install
npx skills add guoyunfeifeifei/browser-3d-game-skill

# Install only to Claude Code
npx skills add guoyunfeifeifei/browser-3d-game-skill -a claude-code

# Install globally
npx skills add guoyunfeifeifei/browser-3d-game-skill -g

# The repo has one skill, but you can specify it explicitly
npx skills add guoyunfeifeifei/browser-3d-game-skill --skill browser-3d-game
```

The CLI supports 80+ harnesses, including OpenCode, Claude Code, Codex, Cursor, Gemini CLI, Windsurf, Cline, Roo Code, Continue, GitHub Copilot, Kiro, Junie, Trae, Warp, Goose, OpenHands, Kilo Code, Augment, Qwen Code, and Zed. See the [supported agents matrix](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

> Verified: this repository installs with `npx skills add ... -a universal` into `.agents/skills/` and with `-a claude-code` into `.claude/skills/`.

## Manual install

Clone/copy the whole repository as a skill folder; the folder name should be `browser-3d-game`.

```bash
# Universal project-level location (read by many harnesses)
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git .agents/skills/browser-3d-game

# OpenCode global
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.config/opencode/skills/browser-3d-game

# Claude Code global
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.claude/skills/browser-3d-game
```

On Windows, replace `~` with `$env:USERPROFILE`.

## Mainstream harness paths

| Harness | Project directory | Global directory | Notes |
|---|---|---|---|
| Universal / Amp / Replit / Universal | `.agents/skills/` | `~/.config/agents/skills/` or `~/.agents/skills/` | The most portable cross-agent location |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` | Also reads `.claude/skills`, `.agents/skills` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | Primary driver of the Agent Skills standard |
| Codex CLI | `.agents/skills/` or `.codex/skills/` | `~/.agents/skills/` or `~/.codex/skills/` | Also reads `AGENTS.md` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` | `~/.gemini/skills/` | Supports Agent Skills; also reads `GEMINI.md` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.cursor/skills/` | Also loads `.claude/skills`, `.codex/skills` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` | Also reads `AGENTS.md` |
| Cline | `.cline/skills/` | `~/.cline/skills/` | Also loads `.claude/skills` |
| Roo Code | `.roo/skills/` | `~/.roo/skills/` | Also reads `.agents/skills` |
| Continue | `.continue/skills/` | `~/.continue/skills/` | Agent Skills support |
| GitHub Copilot | `.agents/skills/` or `.github/skills/` | `~/.copilot/skills/` | Also reads `.claude/skills` |
| Kiro | `.kiro/skills/` | `~/.kiro/skills/` | Also reads `.agents/skills` |
| Junie | `.junie/skills/` | `~/.junie/skills/` | Also reads `.agents/skills` |
| Trae | `.trae/skills/` | `~/.trae/skills/` | Agent Skills support |
| Warp | `.agents/skills/` or `.warp/skills/` | `~/.agents/skills/` | Also reads `.claude/skills`, `.codex/skills` |
| Goose | `.goose/skills/` | `~/.config/goose/skills/` | Also reads `.agents/skills` |
| OpenHands | `.openhands/skills/` | `~/.openhands/skills/` | Also reads `.agents/skills` |
| Kilo Code | `.agents/skills/` | `~/.kilo/skills/` | Agent Skills support |
| Augment | `.augment/skills/` | `~/.augment/skills/` | Agent Skills support |
| Qwen Code | `.qwen/skills/` | `~/.qwen/skills/` | Also reads `.agents/skills` |
| Zed | `.agents/skills/` | `~/.agents/skills/` | Agent Skills support |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` | Gemini ecosystem |
| Factory / Droid | `.agents/skills/` | `~/.factory/skills/` | Agent Skills support |
| Devin | `.devin/skills/` | `~/.config/devin/skills/` | Also compatible with `.windsurf/skills` |
| CodeBuddy | `.codebuddy/skills/` | `~/.codebuddy/skills/` | Agent Skills support |
| Qoder | `.qoder/skills/` | `~/.qoder/skills/` | Agent Skills support |
| Tabnine CLI | `.tabnine/agent/skills/` | `~/.tabnine/agent/skills/` | Agent Skills support |
| Rovo Dev | `.rovodev/skills/` | `~/.rovodev/skills/` | Agent Skills support |
| Aider | — | — | No native skills; see `CONVENTIONS.md` below |
| Amazon Q | `.amazonq/rules/` | — | Rules fallback; see below |

## Harnesses without native skills

### Aider

Aider has no native Agent Skills loader, but it can read `SKILL.md` as read-only context:

```bash
aider --read SKILL.md
```

Or add it to your project's `.aider.conf.yml`:

```yaml
read:
  - path/to/browser-3d-game-skill/SKILL.md
```

The repository's `CONVENTIONS.md` provides the same instructions and a compact rule set.

### Amazon Q

Copy `AGENTS.md` to `.amazonq/rules/browser-3d-game.md`, and keep the full skill at `.agents/skills/browser-3d-game/`; the rule points to the full skill. Amazon Q rules are always-on, so use the compact `AGENTS.md` version rather than the full `SKILL.md`.

### Harnesses that only read `AGENTS.md` / `GEMINI.md`

- `AGENTS.md`: for Codex, Cursor, Windsurf, Devin, OpenHands, Amp, Factory, and similar. Copy it to the project root and keep `.agents/skills/browser-3d-game/`.
- `GEMINI.md`: for older Gemini CLI versions without skills. Prefer `.agents/skills/` or `~/.gemini/skills/`; older versions can read `GEMINI.md`.

## Verify the install

```bash
# The file exists
ls .agents/skills/browser-3d-game/SKILL.md

# Invoke explicitly if your harness supports slash/mention
/browser-3d-game
# or
$browser-3d-game
```

Then ask:

> Use the browser-3d-game skill to plan a browser 3D skate game under 20MB.

If the response follows "constraints → scope → stack → feel prototype → art → level → performance → launch," the skill loaded correctly.

## Compatibility notes

- `SKILL.md` uses only `name`, `description`, and `license` in frontmatter; it does not depend on harness-specific fields.
- The core instructions contain no OpenCode/Claude/Codex-specific commands; install paths and invocation live in this document and README.
- Supporting files use the relative path `references/bfcm-skate-2026-case-study.md`; copying the whole skill folder keeps the reference intact.
- Some harnesses recommend a line/token limit for `SKILL.md`; this skill is about 27KB of English text and is loaded on demand, not into unrelated tasks.

## Sources

- Agent Skills standard: https://agentskills.io
- Agent Skills specification: https://agentskills.io/specification
- skills CLI: https://github.com/vercel-labs/skills
- Supported agents and paths: https://github.com/vercel-labs/skills/blob/main/docs/agents.md
- OpenCode Skills: https://opencode.ai/docs/skills
- Claude Code Skills: https://code.claude.com/docs/en/skills
- Codex Skills: https://developers.openai.com/codex/skills
- Gemini CLI Skills: https://geminicli.com/docs/cli/using-agent-skills/
- Cursor Skills: https://cursor.com/docs/skills
- Windsurf Skills: https://docs.windsurf.com/windsurf/cascade/skills
- Cline Skills: https://docs.cline.bot/customization/skills
- Roo Code Skills: https://docs.roocode.com/features/skills
- GitHub Copilot Agent Skills: https://docs.github.com/en/copilot/concepts/agents/about-agent-skills
- Kiro Skills: https://kiro.dev/docs/skills/
- Junie Skills: https://junie.jetbrains.com/docs/agent-skills.html
- Trae Skills: https://docs.trae.ai/ide/skills
- Warp Skills: https://docs.warp.dev/agents/capabilities/skills/
- Goose Skills: https://goose-docs.ai/docs/guides/context-engineering/using-skills/
- OpenHands Skills: https://docs.openhands.dev/overview/skills
- Kilo Code Skills: https://kilo.ai/docs/customize/skills
- Augment Skills: https://docs.augmentcode.com/cli/skills
- Qwen Code Skills: https://qwenlm.github.io/qwen-code-docs/en/users/features/skills
- Zed Skills: https://zed.dev/docs/ai/skills
