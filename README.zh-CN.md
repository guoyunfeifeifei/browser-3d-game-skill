# Browser 3D Game Skill

[English](README.md) | **简体中文**

一个可移植的 **Agent Skill**：用 **three.js / R3F + WebGPU + Rapier + 程序化 toon 美术** 制作高性能浏览器 3D 游戏。

英文版核心文件是根目录的 `SKILL.md`，中文版是 `SKILL.zh-CN.md`，都遵循开放的 [Agent Skills](https://agentskills.io) 标准。它不是 OpenCode 专用插件，同一份技能可以直接用于 Claude Code、Codex、Gemini CLI、Cursor、Windsurf、Cline、Roo Code、Continue、GitHub Copilot、Kiro、Junie、Trae、Warp、Goose、OpenHands、Kilo Code、Augment、Qwen Code、Zed 等主流 harness。

内容提炼自 Shopify 2026 BFCM 滑板游戏作者 Daniel Beauchamp（[@pushmatrix](https://x.com/pushmatrix)）的 17 条技术线程与 15 条作者回复，并整理成可执行的生产流程、技术模式、预算表和验收清单。

> 这是一个独立的社区整理项目，与 Shopify 官方无关。案例中的帧率、包体、耗时均为作者公开自述的数据，不是通用保证。

## 安装

### 方式一：skills CLI（推荐，自动适配）

需要 Node.js 22.20+。在项目目录运行：

```bash
# 自动检测已安装的 harness，按提示选择
npx skills add guoyunfeifeifei/browser-3d-game-skill

# 只装到 Claude Code
npx skills add guoyunfeifeifei/browser-3d-game-skill -a claude-code

# 装到所有项目（global）
npx skills add guoyunfeifeifei/browser-3d-game-skill -g
```

该 CLI 支持 80+ 个 harness，会自动选择正确的 skills 目录。

### 方式二：手动安装

把仓库克隆为技能目录，目录名建议用 `browser-3d-game`。

```bash
# 项目级通用位置（很多 harness 都会读）
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git .agents/skills/browser-3d-game

# OpenCode 全局
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.config/opencode/skills/browser-3d-game

# Claude Code 全局
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git ~/.claude/skills/browser-3d-game
```

Windows（PowerShell）示例：

```powershell
git clone https://github.com/guoyunfeifeifei/browser-3d-game-skill.git "$env:USERPROFILE\.config\opencode\skills\browser-3d-game"
```

完整的 harness 路径表、降级方案和验证方法见 [PORTABILITY.zh-CN.md](PORTABILITY.zh-CN.md)（英文版：[PORTABILITY.md](PORTABILITY.md)）。

> 中文用户：安装后如果希望 agent 使用中文技能，把 `SKILL.zh-CN.md` 复制为 `SKILL.md`，并把 `references/bfcm-skate-2026-case-study.zh-CN.md` 复制为 `references/bfcm-skate-2026-case-study.md`。

## 使用

在 harness 中直接描述任务即可触发，例如：

- “用 browser-3d-game 做一个网页 3D 滑板游戏”
- “网页 3D 游戏怎么把 draw call 压下来？”
- “帮我评审这个 WebGPU 游戏的技术方案”
- “拆解 Shopify BFCM skate 案例”

如果 harness 支持显式调用，也可以用 `/browser-3d-game` 或 `$browser-3d-game`。

技能会按以下主线工作：**约束 → 范围 → 技术栈 → 手感原型 → 美术/材质 → 关卡 → 内容/联机 → 性能基准 → 资产预算 → 发布 → 验收**。

## Harness 支持

主流 harness 的安装路径：

| Harness | 项目级目录 | 全局目录 |
|---|---|---|
| 通用 / Amp / Replit | `.agents/skills/` | `~/.config/agents/skills/`（也常用 `~/.agents/skills/`） |
| OpenCode | `.opencode/skills/` 或 `.agents/skills/` | `~/.config/opencode/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex CLI | `.agents/skills/` 或 `.codex/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.agents/skills/` 或 `.gemini/skills/` | `~/.gemini/skills/` |
| Cursor | `.agents/skills/` 或 `.cursor/skills/` | `~/.cursor/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Cline | `.cline/skills/` | `~/.cline/skills/` |
| Roo Code | `.roo/skills/` | `~/.roo/skills/` |
| Continue | `.continue/skills/` | `~/.continue/skills/` |
| GitHub Copilot | `.agents/skills/` 或 `.github/skills/` | `~/.copilot/skills/` |
| Kiro | `.kiro/skills/` | `~/.kiro/skills/` |
| Junie | `.junie/skills/` | `~/.junie/skills/` |
| Trae | `.trae/skills/` | `~/.trae/skills/` |
| Warp | `.agents/skills/` 或 `.warp/skills/` | `~/.agents/skills/` |
| Goose | `.goose/skills/` | `~/.config/goose/skills/` |
| OpenHands | `.openhands/skills/` | `~/.openhands/skills/` |
| Kilo Code | `.agents/skills/` | `~/.kilo/skills/` |
| Augment | `.augment/skills/` | `~/.augment/skills/` |
| Qwen Code | `.qwen/skills/` | `~/.qwen/skills/` |
| Zed | `.agents/skills/` | `~/.agents/skills/` |

更多 harness（Antigravity、Factory/Droid、Devin、CodeBuddy、Qoder、Tabnine CLI、Rovo Dev 等）见 [PORTABILITY.zh-CN.md](PORTABILITY.zh-CN.md)。

### 不支持 skills 的 harness

- **Aider**：用 `aider --read SKILL.md`，或参考 `CONVENTIONS.md`。
- **Amazon Q**：把 `AGENTS.md` 复制为 `.amazonq/rules/browser-3d-game.md`。
- **只读 `AGENTS.md` / `GEMINI.md` 的旧版 harness**：使用仓库根目录的 `AGENTS.md` / `GEMINI.md`，并保留 `.agents/skills/browser-3d-game/` 完整技能目录。

## 仓库结构

```text
.
├── SKILL.md                  # English canonical skill
├── SKILL.zh-CN.md            # 中文技能
├── references/
│   ├── bfcm-skate-2026-case-study.md
│   └── bfcm-skate-2026-case-study.zh-CN.md
├── PORTABILITY.md            # English harness guide
├── PORTABILITY.zh-CN.md      # 中文 harness 指南
├── AGENTS.md                 # AGENTS.md-only harness fallback
├── GEMINI.md                 # legacy Gemini CLI fallback
├── CONVENTIONS.md            # Aider read-only context
├── README.md                 # English
├── README.zh-CN.md           # 中文
└── LICENSE
```

- `SKILL.md` / `SKILL.zh-CN.md`：英文/中文主技能文件，包含生产流程、代码模式、预算表、检查清单和交付物模板。
- `references/bfcm-skate-2026-case-study.md` / `.zh-CN.md`：英文/中文原线程逐条拆解、15 条作者回复、18.4MB 资产分布表、可迁移原则与“不要照抄”的部分。
- `PORTABILITY.md` / `PORTABILITY.zh-CN.md`：英文/中文的 OpenCode / Claude Code / Codex / Gemini CLI / Cursor / Windsurf / Cline / Roo / Continue / Copilot / Kiro / Junie / Trae / Warp / Goose / OpenHands / Kilo / Augment / Qwen / Zed 等安装路径。

## 核心内容

- 20MB 以内的浏览器 3D 游戏预算与资产分配
- three.js / R3F v10 alpha / WebGPU / Rapier 技术栈选型与降级
- 轨迹预测、落地辅助、自动技巧、IK、顶点风/绳索摆动
- uber shader、程序化材质、triplanar、Blender 自定义插件
- 静态关卡合并 mesh、运行时 skinned mesh 合并、无 LOD 的适用条件
- WebGPU compute 版 Virtual Shadow Mapping（VSM）
- KTX2、meshopt、HDR、SMAA、场景内 billboard
- WebTransport + relay 的轻量联机
- 真机 benchmark 矩阵、CI 预算、agent 循环优化
- 任务/挑战/隐藏关卡/国家旗帜等低成本内容层
- 验收清单与 12 条反模式

## 兼容性设计

- `SKILL.md` 只使用 `name`、`description`、`license` 三个 frontmatter 字段，不依赖某个 harness 的扩展字段。
- 核心指令不包含 OpenCode / Claude / Codex 等专有命令；安装路径和调用方式放在 README 与 PORTABILITY 中。
- 支持文件使用相对路径 `references/bfcm-skate-2026-case-study.md`，整个技能目录复制后引用不会断。
- 不支持 skills 的 harness 使用 `AGENTS.md` / `GEMINI.md` / `CONVENTIONS.md` 降级。

## 来源

- 作者线程：https://x.com/pushmatrix/status/2128134410180448618
- 资产分布回复：https://x.com/pushmatrix/status/2128258280438833576
- 游戏：https://bfcm.shop/skate
- 作者主页：https://x.com/pushmatrix

## License

本项目采用 [MIT License](LICENSE)。
