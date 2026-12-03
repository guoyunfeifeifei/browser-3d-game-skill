# Browser 3D Game Skill — AGENTS.md fallback

This repository packages the `browser-3d-game` skill for the open **Agent Skills** standard. It is not OpenCode-specific: the same `SKILL.md` works in Claude Code, Codex, Gemini CLI, Cursor, Windsurf, Cline, Roo Code, Continue, GitHub Copilot, Kiro, Junie, Trae, Warp, Goose, OpenHands, Kilo Code, Augment, Qwen Code, Zed, and any other harness that implements the standard.

This file is the fallback for harnesses that read `AGENTS.md` but do not load `SKILL.md`.

## Before planning or coding

Read the full skill first:

- If installed as a skill: `.agents/skills/browser-3d-game/SKILL.md` (or your harness-specific skills directory)
- In this repo: `SKILL.md`
- For the source breakdown: `references/bfcm-skate-2026-case-study.md`

If the full skill is not available, use the compact rules below and ask the user to install it.

## When to use

Use this skill when the task involves:

- building or reviewing a browser 3D game (three.js / R3F / WebGPU / Rapier)
- a stylized arcade, skate, sports, parkour, or brand-interactive 3D game
- a hard download budget (for example <20MB) or mobile + desktop performance targets
- draw calls, shader variants, KTX2, meshopt, merged meshes, virtual shadow maps
- trajectory prediction, landing assist, auto-tricks, IK, or secondary motion
- WebTransport multiplayer presence
- deconstructing the Shopify BFCM skate case study

Do not use it for large open worlds, photoreal 3A, server-authoritative physics, or projects that must support very old browsers without a fallback.

## Compact rules

1. **Constraints first.** Write down the download budget, frame-rate targets, target devices, team size, and timeline before choosing features.
2. **One level, one core loop.** A dense single level with quests/challenges/secret content beats many shallow levels for this format.
3. **Draw calls first.** Merge static geometry, instance repeats, atlas materials, and merge modular characters at runtime.
4. **Art direction is a performance strategy.** Toon/flat shading, hard shadows, outlines, and low-poly assets can be both the look and the optimization.
5. **Use an uber shader.** One configurable world shader with procedural patterns and triplanar mapping can replace many materials and textures.
6. **Textures are not the default.** Keep them few; use KTX2 for the ones you need. Use meshopt for geometry.
7. **Feel before content.** A capsule controller, jump buffer, coyote time, trajectory prediction, landing assist, and auto-tricks make the game feel good early.
8. **Benchmark on real devices.** Keep a device/browser/resolution/quality matrix and a baseline. Optimize against measurements, not guesses.
9. **Multiplayer can be presence-only.** Sync positions/flags at a fixed rate over WebTransport datagrams; do not build authoritative physics unless the design requires it.
10. **Ship a secret.** A hidden level or reward for completing all quests/challenges is a cheap, high-value community hook.

## First 48 hours

1. R3F + WebGPU + Rapier scene with a fixed timestep.
2. Capsule + follow camera + one ramp/platform.
3. Trajectory prediction and landing assist.
4. One auto-trick and a landing animation.
5. Record baseline frame time, draw calls, triangles.
6. Only then start art, level, UI, and content.

## Reference targets from the case

These are case-study numbers, not universal guarantees:

- <20MB total download (~18.4MB in the case)
- 4K/120fps target on desktop; mobile support required
- <500k triangles for the level
- 300+ handmade level iterations
- Virtual Shadow Mapping: ~0.1ms desktop / ~1ms mobile
- Runtime skinned-mesh merge: ~0.15ms
- 170+ countries playing

## Full documentation

- `SKILL.md` — complete playbook, code patterns, budgets, checklists
- `references/bfcm-skate-2026-case-study.md` — source thread breakdown and asset table
- `PORTABILITY.md` — install paths for every supported harness
- Chinese versions: `SKILL.zh-CN.md`, `references/bfcm-skate-2026-case-study.zh-CN.md`, `PORTABILITY.zh-CN.md`
- Repository: https://github.com/guoyunfeifeifei/browser-3d-game-skill
