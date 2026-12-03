# Browser 3D Game Skill — Aider

Aider has no native Agent Skills loader, but it can read the full skill as read-only context.

## Load the skill

From this repository:

```bash
aider --read SKILL.md
```

Or add it to `.aider.conf.yml` in your project:

```yaml
read:
  - path/to/browser-3d-game-skill/SKILL.md
```

You can also read the case study:

```bash
aider --read SKILL.md --read references/bfcm-skate-2026-case-study.md
```

## Compact rules

- Constraints first: download budget, frame rate, devices, timeline.
- One dense level, one core loop.
- Draw calls first: merge static geometry, instance, atlas, runtime skinned-mesh merge.
- Toon/flat art + hard shadows + outlines is both style and performance strategy.
- Uber shader + procedural patterns + triplanar; few textures, KTX2; meshopt geometry.
- Feel first: capsule controller, jump buffer, coyote time, trajectory prediction, landing assist, auto-tricks.
- Benchmark on real phones; keep a device/browser/resolution/quality matrix.
- Multiplayer can be presence-only over WebTransport datagrams.
- Ship a secret level/reward for completion.

Full skill: `SKILL.md` (Chinese: `SKILL.zh-CN.md`)
Case study: `references/bfcm-skate-2026-case-study.md` (Chinese: `.zh-CN.md`)
