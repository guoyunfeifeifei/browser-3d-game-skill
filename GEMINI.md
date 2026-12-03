# Browser 3D Game Skill — Gemini CLI

This repository packages the portable `browser-3d-game` Agent Skill.

Gemini CLI supports the open Agent Skills standard. Preferred install:

```bash
npx skills add guoyunfeifeifei/browser-3d-game-skill -a gemini-cli
```

Or install the folder manually to `.agents/skills/browser-3d-game/` (project) or `~/.gemini/skills/browser-3d-game/` (global).

If your Gemini CLI version does not support skills, treat this file as context and read `SKILL.md` before planning. The compact rules:

- Constraints first: download budget, frame rate, devices, timeline.
- One dense level, one core loop.
- Draw calls first: merge, instance, atlas, runtime character merge.
- Toon/flat art + hard shadows + outlines is both style and performance strategy.
- Uber shader + procedural patterns + triplanar; few textures, KTX2; meshopt geometry.
- Feel first: capsule controller, jump buffer, coyote time, trajectory prediction, landing assist, auto-tricks.
- Benchmark on real phones; keep a device/browser/resolution/quality matrix.
- Multiplayer can be presence-only over WebTransport datagrams.
- Ship a secret level/reward for completion.

Full skill: `SKILL.md` (Chinese: `SKILL.zh-CN.md`)
Case study: `references/bfcm-skate-2026-case-study.md` (Chinese: `.zh-CN.md`)
Install paths: `PORTABILITY.md`
