# Browser 3D Game Skill

**English** | [简体中文](README.zh-CN.md)

A portable **Agent Skill** for building high-performance browser 3D games with **three.js / R3F + WebGPU + Rapier + procedural toon art**.

The canonical skill is `SKILL.md` at the repository root. It follows the open [Agent Skills](https://agentskills.io) standard and is not tied to OpenCode: the same skill works in Claude Code, Codex, Gemini CLI, Cursor, Windsurf, Cline, Roo Code, Continue, GitHub Copilot, Kiro, Junie, Trae, Warp, Goose, OpenHands, Kilo Code, Augment, Qwen Code, Zed, and any other harness that implements the standard.

The content is distilled from Shopify's 2026 BFCM skate game: 17 technical tweets and 15 author replies by Daniel Beauchamp ([@pushmatrix](https://x.com/pushmatrix)), organized into an executable production process, technical patterns, budget tables, and acceptance checklists.

> This is an independent community project, not affiliated with Shopify. The frame rates, build sizes, and timings are the author's publicly reported case data, not universal guarantees.

## Install

### Option 1: skills CLI (recommended, auto-detects harnesses)

Requires Node.js 22.20+. Run this in your project:

```bash
# Auto-detect installed harnesses and choose where to install
npx skills add guoyunfeifeifei/browser-3d-game-skill

# Install only to Claude Code
npx skills add guoyunfeifeifei/browser-3d-game-skill -a claude-code

# Install globally
npx skills add guoyunfeifeifei/browser-3d-game-skill -g
```

The CLI supports 80+ harnesses and selects the correct skills directory for each.

### Option 2: manual install

Clone the repository as a skill folder. The folder name should be `browser-3d-game`.

```bash
# Universal project-level location (read by many harnesses)
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git .agents/skills/browser-3d-game

# OpenCode global
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.config/opencode/skills/browser-3d-game

# Claude Code global
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.claude/skills/browser-3d-game
```

Windows (PowerShell):

```powershell
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git "$env:USERPROFILE\.config\opencode\skills\browser-3d-game"
```

See [PORTABILITY.md](PORTABILITY.md) for the full harness path table, fallbacks, and verification steps.

## Use

Describe the task in your harness. Examples:

- "Use browser-3d-game to plan a browser skate game under 20MB."
- "How do I reduce draw calls in a WebGPU game?"
- "Review this browser 3D game architecture."
- "Break down the Shopify BFCM skate case study."

If your harness supports explicit invocation, use `/browser-3d-game` or `$browser-3d-game`.

The skill follows this pipeline: **constraints → scope → stack → feel prototype → art/materials → level → content/multiplayer → performance → asset budget → launch → acceptance**.

## Harness support

| Harness | Project directory | Global directory |
|---|---|---|
| Universal / Amp / Replit | `.agents/skills/` | `~/.config/agents/skills/` (also often `~/.agents/skills/`) |
| OpenCode | `.opencode/skills/` or `.agents/skills/` | `~/.config/opencode/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex CLI | `.agents/skills/` or `.codex/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` | `~/.gemini/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.cursor/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Cline | `.cline/skills/` | `~/.cline/skills/` |
| Roo Code | `.roo/skills/` | `~/.roo/skills/` |
| Continue | `.continue/skills/` | `~/.continue/skills/` |
| GitHub Copilot | `.agents/skills/` or `.github/skills/` | `~/.copilot/skills/` |
| Kiro | `.kiro/skills/` | `~/.kiro/skills/` |
| Junie | `.junie/skills/` | `~/.junie/skills/` |
| Trae | `.trae/skills/` | `~/.trae/skills/` |
| Warp | `.agents/skills/` or `.warp/skills/` | `~/.agents/skills/` |
| Goose | `.goose/skills/` | `~/.config/goose/skills/` |
| OpenHands | `.openhands/skills/` | `~/.openhands/skills/` |
| Kilo Code | `.agents/skills/` | `~/.kilo/skills/` |
| Augment | `.augment/skills/` | `~/.augment/skills/` |
| Qwen Code | `.qwen/skills/` | `~/.qwen/skills/` |
| Zed | `.agents/skills/` | `~/.agents/skills/` |

More harnesses (Antigravity, Factory/Droid, Devin, CodeBuddy, Qoder, Tabnine CLI, Rovo Dev, etc.) are listed in [PORTABILITY.md](PORTABILITY.md).

### Harnesses without native skills

- **Aider:** use `aider --read SKILL.md`, or see `CONVENTIONS.md`.
- **Amazon Q:** copy `AGENTS.md` to `.amazonq/rules/browser-3d-game.md`.
- **Older harnesses that only read `AGENTS.md` / `GEMINI.md`:** use the root `AGENTS.md` / `GEMINI.md` and keep the full skill at `.agents/skills/browser-3d-game/`.

## Repository layout

```text
.
├── SKILL.md                  # English canonical skill
├── SKILL.zh-CN.md            # Chinese skill
├── references/
│   ├── bfcm-skate-2026-case-study.md
│   └── bfcm-skate-2026-case-study.zh-CN.md
├── PORTABILITY.md            # English harness guide
├── PORTABILITY.zh-CN.md      # Chinese harness guide
├── AGENTS.md                 # AGENTS.md-only harness fallback
├── GEMINI.md                 # legacy Gemini CLI fallback
├── CONVENTIONS.md            # Aider read-only context
├── README.md                 # English
├── README.zh-CN.md           # Chinese
└── LICENSE
```

- `SKILL.md` / `SKILL.zh-CN.md`: the English/Chinese playbook with production process, code patterns, budget tables, checklists, and deliverable templates.
- `references/bfcm-skate-2026-case-study.md` / `.zh-CN.md`: the English/Chinese source breakdown, 15 author replies, the 18.4MB asset table, transferable principles, and the "what not to copy" section.
- `PORTABILITY.md` / `PORTABILITY.zh-CN.md`: English/Chinese install paths for OpenCode, Claude Code, Codex, Gemini CLI, Cursor, Windsurf, Cline, Roo, Continue, Copilot, Kiro, Junie, Trae, Warp, Goose, OpenHands, Kilo, Augment, Qwen, Zed, and more.

## What's inside

- A sub-20MB browser 3D game budget and asset allocation
- three.js / R3F v10 alpha / WebGPU / Rapier selection and fallbacks
- Trajectory prediction, landing assist, auto-tricks, IK, vertex wind/rope sway
- Uber shader, procedural materials, triplanar mapping, a custom Blender plugin
- Static level merging, runtime skinned-mesh merging, and when no-LOD works
- WebGPU compute Virtual Shadow Mapping (VSM)
- KTX2, meshopt, HDR, SMAA, in-world billboards
- WebTransport + relay for lightweight multiplayer
- Real-device benchmark matrix, CI budgets, agent-loop optimization
- Quests/challenges/hidden level/country flags as low-cost content layers
- Acceptance checklists and 12 anti-patterns

## Compatibility design

- `SKILL.md` uses only `name`, `description`, and `license` in frontmatter; no harness-specific fields.
- The core instructions contain no OpenCode/Claude/Codex-specific commands; install paths and invocation live in README/PORTABILITY.
- Supporting files use the relative path `references/bfcm-skate-2026-case-study.md`; copying the whole skill folder keeps the link intact.
- Harnesses without skills use `AGENTS.md` / `GEMINI.md` / `CONVENTIONS.md` as fallbacks.

## Sources

- Author thread: https://x.com/pushmatrix/status/2128134410180448618
- Asset distribution reply: https://x.com/pushmatrix/status/2128258280438833576
- Game: https://bfcm.shop/skate
- Author: https://x.com/pushmatrix

## License

MIT. See [LICENSE](LICENSE).
