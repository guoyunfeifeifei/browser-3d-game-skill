---
name: browser-3d-game
description: Build high-performance browser 3D games with three.js/R3F, WebGPU, Rapier, and procedural toon art. Covers a sub-20MB download budget, merged meshes, KTX2/meshopt, virtual shadow maps, trajectory prediction, WebTransport multiplayer, and real-device benchmarking. Use for browser/web 3D games, arcade/skate/sports games, performance reviews, or deconstructing the Shopify BFCM skate case study.
license: MIT
---

# Browser 3D Game Production

This skill is distilled from Shopify's 2026 BFCM skate game: 17 technical tweets and 15 author replies by Daniel Beauchamp ([@pushmatrix](https://x.com/pushmatrix)). The goal is not to clone that game, but to reuse its production method: **let extreme download and performance constraints drive scope, art direction, and technical choices**, and ship a single-level, stylized, high-frame-rate 3D game that runs in a mobile browser. Use the case's 3-month timeline as a reference, not a promise.

Full source breakdown, asset table, and author replies: `references/bfcm-skate-2026-case-study.md`.

## Scope

- **Good fit:** a single-level or small-scope stylized game; arcade, skate, sports, parkour, or brand-interactive 3D; a hard download/frame-rate budget; mobile must be playable.
- **Poor fit:** open worlds, photoreal AAA, large-scale multiplayer, authoritative physics, or projects that must support very old browsers without a fallback. You can borrow individual techniques, but do not copy the whole pipeline.

## Three things to remember

1. **A 20MB build is not a compression pass.** It is the result of scope, art direction, and pipeline. In the case, the level was 40% of the download; world/UI textures were only 11% (clothing textures were another 15%).
2. **Draw calls are the first enemy.** Merged meshes, one shader for the world, and runtime character merging matter more than micro-optimizations.
3. **Feel comes before content.** Get the capsule controller, trajectory prediction, and auto-tricks to feel good first; then add levels and quests.

## Quick start: the first 48 hours

Do not start with art, story, or menus. Build a grey-box vertical slice:

1. R3F + WebGPU + Rapier scene with a working frame loop and fixed timestep.
2. Capsule + follow camera + one ramp/platform. You can roll, jump, and land.
3. Trajectory prediction + landing assist, tuned until it feels forgiving but not out of control.
4. One auto-trick + landing animation to validate "low skill floor, high spectacle."
5. Record a baseline with GPU timestamps/Chrome tracing: frame time, draw calls, triangles.
6. Only then start art, level, UI, and content.

**Grey-box gate:** you can skate a grey-box level for 30 seconds without falling, and the target device hits its frame budget. Then move on.

---

## 0. Before you start: put the constraints on one page

Create `GAME_BRIEF.md` and make every item measurable. A constraint without a number is not a constraint.

| Dimension | Question to answer | Suggested target (adjust per project) |
|---|---|---|
| Platform | Desktop / iOS / Android / low-end Android? WebGPU coverage? | Desktop first; mobile must be tested on real devices |
| Frame rate | Desktop 120 or 60? Mobile 60 or 30? | 8.3ms desktop, 16.6ms mobile frame budget |
| Resolution | Is 4K the render resolution or output resolution? | Dynamic resolution + quality tiers |
| Download | Initial / full build limits? | Full build <20MB, keep 10% headroom |
| Time to play | Click to controllable? | Set the target before designing loading |
| Levels | How many? How big? | **1** dense level |
| Characters | Modular or one-piece? | Modular + runtime merge |
| Multiplayer | Needed? Authoritative physics? | Non-authoritative position sync is enough |
| Brand | Should data/product enter the world? | In-world billboards that do not interrupt play |
| Team | How many people, how many months, art capacity? | 3 months, small team |
| Success | Session length, shares, conversion, retention? | Pick one primary metric |

**Scope rule:** for every new system, ask "does it directly serve the fun of the core 30 seconds?" If you cannot answer, cut it.

---

## 1. Scope the game: one level, one action, three content layers

The case's content structure is a useful template:

1. **Core movement:** WASD + Space; roll, grind, land.
2. **Performance system:** trajectory prediction + auto-tricks, so the player "looks good."
3. **Goals:** quests, challenges, collectibles.
4. **Secret layer:** a hidden level after all quests/challenges (Atlantis in the case).
5. **Social layer:** country flags and a sense of other players (170+ countries in the case).
6. **Brand layer:** in-world billboards showing Black Friday data; a transition back to the dashboard.

**Explicitly out of scope:** open world, multiple biomes, inventory, dialogue trees, complex combat, UGC, authoritative physics servers, ten enemy types. Iterating one level 300 times is a better use of time than building ten mediocre levels.

---

## 2. Choose the stack: every layer needs a fallback

| Layer | Case choice | Why | Risk / fallback |
|---|---|---|---|
| App | React + @react-three/fiber v10 alpha | Declarative scene graph; UI and 3D in one stack | Alpha APIs change; pin versions, keep a WebGL path |
| Rendering | three.js WebGPU renderer | Compute shaders, HDR, modern GPU features | WebGPU coverage; fall back to WebGLRenderer |
| Physics | Rapier + capsule collider | Fast, small, enough for arcade feel | WASM load; custom arcade controller is an option |
| Geometry | meshopt | Small downloads, fast decode | Decoder cost; validate in the build |
| Textures | KTX2 / Basis | GPU-compressed; avoids main-thread decode, saves VRAM | Tooling complexity; use sparingly |
| Shadows | Custom Virtual Shadow Mapping (WebGPU compute) | Hard shadows are core to the toon look; avoids huge bakes/CSM | High complexity; fall back to baked/CSM |
| Post | Outline + SMAA + bloom/tonemap | Hand-drawn edges, anti-aliasing, HDR glow | Limit passes on mobile |
| Multiplayer | WebTransport datagrams + relay | UDP semantics for high-frequency positions | Needs HTTP/3; WebSocket fallback |
| Art | Blender + custom plugin | Procedural materials, low-poly, hand-drawn feel | Build the plugin early or pay later |
| Audio | Custom soundtrack + Web Audio | Atmosphere and brand memory | Compression, loop points, mobile autoplay |
| UI | DOM overlay + in-world billboards | Accessible text, easy iteration | Avoid drawing lots of text in canvas |

**R3F discipline:** React owns structure and low-frequency UI. Per-frame changes (position, camera, material uniforms) mutate objects inside `useFrame`; **do not setState every frame**, or React reconciliation becomes an invisible tax on your frame budget.

---

## 3. Feel prototype: make rolling feel good first

### 3.1 Controller

- Capsule collision, fixed-timestep physics, interpolated rendering.
- Camera-relative movement; turn rate decreases with speed so the player cannot snap 180°.
- Jump buffer, coyote time, landing grace.
- Detect slopes/rails with rays or triggers; preserve momentum when leaving an edge.
- Keep failure cheap: quick respawn, no long interruption.

### 3.2 Trajectory prediction and landing assist

The key design choice in the case: **do not demand a precise landing; predict it, send the player to the optimal spot, and play a trick automatically**. That is the core of a marketing/arcade game: low skill floor, high spectacle.

Pseudo-code:

```ts
type Landing = { point: Vector3; normal: Vector3; t: number };

function predictLanding(pos: Vector3, vel: Vector3, world: World, gravity = -9.81, maxT = 2): Landing | null {
  const p = pos.clone();
  const v = vel.clone();
  const dt = 1 / 60;

  for (let t = 0; t < maxT; t += dt) {
    v.y += gravity * dt;
    p.addScaledVector(v, dt);

    // Short ray from the capsule bottom, down/along velocity.
    const hit = world.castRay(p, v.clone().normalize(), 0.3);
    if (hit) return { point: p.clone(), normal: hit.normal, t };
  }
  return null;
}
```

(The API is illustrative; adapt it to your physics engine.)

Landing-assist rules:

- Enable only while airborne and above a speed threshold.
- Search a cone/sphere around the predicted point for surfaces tagged "landable" (ramps, platforms, rail exits).
- Use **limited acceleration** to push horizontal velocity toward the target; never teleport. Preserve forward speed.
- Align to the surface normal on landing; play a landing animation/particles.
- If no valid landing exists, do not force a save; let physics happen, or the assist loses trust.
- Expose assist strength as a tuning parameter for device, difficulty, and player skill.

### 3.3 Auto-tricks

State machine: `grounded → takeoff → air → trick → landing → grounded`.

- Record airtime, speed, and input direction at takeoff.
- In the air, choose a trick from airtime, spin input, and available animations.
- Crossfade trick and landing poses; snap to the target pose before landing to avoid foot sliding.
- Add cooldowns and weights so the same trick does not play every time.
- A trick is **performance**, not cheating: show its name/combo in the UI so the player understands what happened.

### 3.4 IK and secondary motion

- Base animation + procedural layers: lean left/right, crouch, landing compression.
- Use IK on a few bones (spine, legs), not full-body IK; avoid cost and jitter.
- Cloth/leaves: vertex-shader wind. Ropes/cables: simple sway when grinding; do not simulate them with physics.
- These details improve feel a lot at low cost.

### 3.5 Mobile input

The case confirms: **support both swipes and buttons**. Do not choose one.

- Landscape-first; respect safe areas.
- Left virtual stick/swipe, right jump/trick buttons; full-screen swipe is also valid.
- Touch targets at least 44px; allow remapping/opacity.
- On first mobile launch, give a very short, skippable tutorial; do not dump text.

### 3.6 Find a domain expert

The case worked with skate physics expert @Der_Kevin. **Feel is not something a programmer tunes alone in a room**:

- Run a real-device/real-person playtest at least weekly; record input and trajectories.
- Let the expert define "a good landing" and "a good grind," then translate that into parameters.
- Expose parameters in a debug panel and tune live; do not recompile for every change.

---

## 4. Art and rendering: style is a performance strategy

The case's Jet Set Radio-inspired look was not arbitrary: flat color blocks, hard shadows, outlines, and low-poly assets are naturally suited to low bandwidth and high frame rates.

### 4.1 The toon trio

1. **Flat/stepped lighting:** albedo + a small ramp; avoid complex PBR.
2. **Hard shadows:** shadows are part of the style, not an optional extra.
3. **Outlines:** an outline pass with thickness and a subtle uneven wobble; fade with distance to avoid noise; SMAA for jagged edges.

### 4.2 Uber shader: one shader for the whole world

Goal: **draw calls grow with material types, not with object count**.

- One world shader; a pattern ID selects checkerboard, wood, concrete, tile, etc.
- Procedural functions generate patterns; layer grain, splotches, and stains.
- Many surfaces have no UVs: use triplanar mapping (blend three projections by normal).
- Use vertex color/AO for large-scale variation instead of textures.
- Use uniform branches/switch; do not compile a variant per material; keep shader code compact.
- All world objects share the same lighting/fog/shadow code.

Pseudo-code:

```glsl
// In the fragment shader, select a procedural function by pattern.
vec3 albedo = patternColor(uPattern, vWorldPos, vNormal, vColor);
albedo *= grain(vWorldPos * uGrainScale);
albedo = mix(albedo, splotchColor, splotchMask(vWorldPos));
```

### 4.3 Blender custom plugin

The case authored procedural materials with a Blender plugin. This is a pipeline decision:

- Artists choose a pattern and tune scale/color/grain/splotch in Blender with live preview.
- On export, write parameters into glTF extras or a tiny data texture.
- At runtime, map parameters to uniforms; do not export lots of textures.
- Build the plugin early. Adding it after 300 level versions is expensive.

### 4.4 Characters: merge skinned meshes at runtime

The case merges head/top/bottom/shoes into one skinned mesh in about **0.15ms**.

Pattern:

- All parts share one skeleton and animation set.
- Atlas the part textures into one (or a few) textures.
- Merge geometry at spawn; remap `skinIndex`/`skinWeight` and keep skin attributes.
- Cache the merged result per outfit; rebuild only on outfit change, never every frame.
- Target one draw call per character (or a few by material).

### 4.5 Shadows: Virtual Shadow Mapping

The case's trade-off:

- Baked shadows: huge textures or blurry results.
- Cascaded shadow maps: too expensive on mobile.
- Custom VSM: split the world into a huge virtual grid of tiny tiles; WebGPU compute inspects what the camera sees; render only newly visible tiles; cache them on the GPU.
- Cost: **0.1ms desktop, 1ms mobile**.
- Hard shadows preserved the toon look and distant detail.

Implementation notes (advanced; adopt carefully):

- A page table maps virtual tiles to a physical shadow atlas.
- A compute pass marks visible/dirty tiles; allocate, render, cache on demand.
- Static tiles render once; mark dirty when dynamic objects pass through.
- Sample with depth compare/filtering; handle page borders/leaks.
- Without graphics-engineering experience, start with baked + local dynamic shadows; do not let VSM sink the project.

### 4.6 HDR and post-processing

- WebGPU HDR framebuffer (e.g. rgba16float) makes the sun, neon, and glows brighter.
- Tone mapping + bloom + color grading; output to sRGB.
- Control post passes by quality tier; reduce bloom resolution/skip secondary passes on mobile.
- The case uses post-processing for the "return to dashboard" transition instead of loading a new page.

### 4.7 In-world billboards

- All billboards share one shader; data arrives via uniforms/instance attributes.
- **Do not use render textures** to put UI into the scene; draw procedurally or sample a small data texture.
- Brand data should feel like part of the world, not a sticker ad.
- The case uses in-world billboards for Shopify Black Friday data, then transitions back to the dashboard.

---

## 5. Build the level: 300 versions is a method, not busywork

The case: one level, **300+ handmade iterations**, final **<500k triangles**, mostly **one giant merged mesh without LODs**.

### 5.1 Pipeline

1. Blockout in Blender; run the capsule through it to validate ramps, grinds, and landing space.
2. Tag landable surfaces, rails, challenge points, and secret areas.
3. Merge static geometry by material; export glTF + simplified collision.
4. One merged mesh at runtime; frustum/sector culling; no LOD needed.
5. Separate collision from rendering: merge the render mesh, use simplified meshes/primitives for collision.
6. One-click export and one-click run; version number + screenshot + playtest notes.

### 5.2 Why no LOD can work

- Single level, constrained camera, static geometry; merged mesh + frustum/sector culling is enough.
- 500k triangles is not a lot for a modern GPU; the real bottleneck is draw calls and shaders.
- If the level is an open world, multiple regions, or full of dynamic objects, LOD is still necessary. **Do not turn this into dogma.**

### 5.3 Level design checks

- Can the player hit "jump → land → auto-trick" in the first 30 seconds?
- Does every area have a clear visual anchor (billboard, color, landmark)?
- Do rails/ramps have enough entry/exit space?
- Is falling cheap and fast to recover from?
- Can challenge points be seen, understood, and completed?
- Does the secret level have clues rather than pure randomness?

---

## 6. Content, multiplayer, and brand layer

### 6.1 Quests and challenges

- The case has quests + challenges; one player completed 8/8 quests, and the author confirmed a secret level after all challenges and quests.
- Design quests to guide players toward the fun parts of the level, not as a checklist of errands.
- Challenges give a reason to replay; rewards can be cosmetics/flags/secret clues.
- The hidden level (Atlantis) rewards completion and creates community buzz.

### 6.2 Multiplayer: sync only what you need

The case broadcasts player positions to a relay server over **WebTransport**, using UDP semantics: high frequency, loss-tolerant.

- Sync position/facing/animation state/flags only; do not sync authoritative physics.
- Fixed send rate (e.g. 10–20Hz); interpolate/extrapolate on clients; snap when far away.
- Interest management: send only to nearby players; the relay does no heavy physics.
- Handle loss/reordering/latency; offer a "disable multiplayer" option.
- Fallback: WebSocket works, but high-frequency positions suffer TCP head-of-line blocking.
- Flags are a cheap social hook: added late in the case and still reached 170+ countries.

### 6.3 Audio

- A custom soundtrack is more memorable than a library; the case worked with j3n2000.
- Seamless loop points; respect mobile autoplay (start after first interaction).
- Layer SFX: roll, land, grind, trick, UI; compress to mono/low bitrate.
- Audio is part of the budget: the case's SFX were 1.05MB (6%).

### 6.4 Brand layer

- If the game is brand marketing, ask first: "how do the brand's data/products become part of the world?"
- The case uses Black Friday data billboards + a dashboard transition; the game itself is a data visualization.
- Keep brand placement restrained: environmental paint, billboards, NPC clothing; never interrupt play.
- Pure front-end code can be hosted on Shopify and similar platforms; realtime services deploy separately.

---

## 7. Performance engineering: make optimization a pipeline

### 7.1 Budget table

| Metric | Desktop target | Mobile target | Measurement |
|---|---|---|---|
| Frame time p95 | 8.3ms (120fps) | 16.6ms (60fps) | PerformanceObserver / GPU timestamp |
| Draw calls | Grows with materials/characters, not objects | Same, stricter | RenderDoc / WebGPU debug |
| Triangles | Case <500k | Same or lower | Engine stats |
| Texture memory | Few GPU-compressed textures (KTX2) | Less | GPU memory query |
| JS heap | Stable, no per-frame allocation | Same | Performance.memory / heap snapshot |
| Download | <20MB | Same | Network panel / bundle analyzer |
| Time to play | Set the target | Stricter | Custom mark |

### 7.2 Benchmark matrix

Do not test only "my computer." Cover at least:

- Devices: low-end Android, mid-range Android, iPhone, desktop integrated GPU, desktop discrete GPU.
- Browsers: Chrome/Edge, Safari, Firefox (by audience).
- Resolutions: 720p / 1080p / 1440p / 4K; dynamic resolution on/off.
- Quality tiers: Low / Medium / High / Ultra.
- Scenarios: open area, grind/ropes, crowd, billboards, dashboard transition, first load, respawn.
- Network: 4G, weak signal, high latency, packet loss.

### 7.3 Optimization order

1. **Scope and layout:** reduce visible objects, merge regions, control sightlines.
2. **Draw calls:** merge static meshes, batch characters, instance, atlas.
3. **Shader variants:** uber shader, remove unused features, merge similar variants.
4. **Overdraw/post:** transparent layers, particles, bloom resolution.
5. **Textures:** count, resolution, KTX2, mipmaps.
6. **Geometry:** meshopt, decimate, compress vertex attributes.
7. **Physics/network tick:** fixed step, sleep, lower send rate.

### 7.4 Automated benchmarking

The case author kept multiple phones connected and benchmarking continuously, and had agents loop to find "where to trim/combine shaders while keeping memory low."

How to apply it:

- Run benchmark scenes on every PR in CI; compare against baseline; fail if p95 regresses beyond a threshold.
- Collect frame time, draw calls, and VRAM with Playwright/CDP/WebGPU timestamps.
- Use a real-device lab (USB/remote device farm), not only emulators.
- Agent loop: read traces → find the most expensive shader variant/material → propose merges/cuts → open a PR → human review.
- Put "performance budget" into the Definition of Done, not into a pre-launch panic.

---

## 8. Asset budget: the case's 18.4MB distribution

| Asset category | Download size | Share | Takeaway |
|---|---:|---:|---|
| Beach level — beach.glb | 7.30 MB | 40% | The level is the largest asset; merge + meshopt |
| Wearable models + clothing textures | 2.74 MB | 15% | Modular characters; atlases |
| JavaScript (physics/rendering) | 2.23 MB | 12% | JS is significant; tree-shake/code split |
| Other world/UI textures and images | 2.05 MB | 11% | Few KTX2 textures; do not overuse |
| Sound effects | 1.05 MB | 6% | Compress, mono, loop |
| Other data (ivy/lighting/dashboard recordings/loader) | 0.91 MB | 5% | Data needs a budget too |
| NPC models | 0.80 MB | 4% | Reuse skeletons/animations |
| Rider model + animations | 0.75 MB | 4% | Animation compression |
| KTX2 decoder | 0.26 MB | 1% | Necessary overhead |
| Prop models | 0.13 MB | <1% | Merge |
| Fonts + CSS | 0.12 MB | <1% | Subset |
| **Total** | **~18.4 MB** | **100%** | The case had ~8% headroom; aim for 10% |

**Conclusion:** textures are not the main budget; level geometry, characters, and JS are. Get the level and character pipelines right before obsessing over texture compression.

---

## 9. Launch and live operations

- **Static-first:** the game is pure front-end; CDN + Brotli + long cache + versioned filenames.
- **Progressive loading:** load only what is playable first; lazy-load the rest by area/chapter; show real progress.
- **Shader warm-up:** WebGPU pipeline compilation can hitch the first frame; warm up common materials during loading/tutorial.
- **WebTransport:** needs HTTPS/HTTP3; prepare a WebSocket fallback; deploy the relay separately and scale it.
- **Mobile QA:** iOS Safari, Android Chrome, low-end devices, weak networks, backgrounding, orientation, safe areas, touch.
- **Monitoring:** frame rate, load failures, WebGPU init failures, network errors, stuck levels.
- **Community:** the case author kept replying in the comments with asset distribution, the hidden level, mobile input, etc.; the tech thread itself was marketing.
- **Fast fixes:** fix launch bugs quickly; players reported a day-one bug and the team fixed it fast.

---

## 10. Acceptance checklist

### Scope
- [ ] One core level/core action that shows the fun within 30 seconds.
- [ ] Every system answers "how does it serve the core fun?"
- [ ] A hidden level/reward/community hook exists.

### Feel
- [ ] Keyboard/mouse and touch can both move, jump, and trick.
- [ ] Trajectory prediction/landing assist exists without removing control.
- [ ] Auto-tricks/performance system creates a low floor and high spectacle.
- [ ] IK/secondary motion keeps the character from feeling stiff.
- [ ] A domain expert/real playtest validates feel at least every two weeks.

### Art
- [ ] The stylized direction also lowers rendering cost (toon/flat/hard shadows/low-poly).
- [ ] World materials use an uber shader + procedural patterns, not many textures.
- [ ] Characters are modular merged skinned meshes with controlled draw calls.
- [ ] Outlines have thickness/wobble/distance fade; SMAA works.
- [ ] The shadow solution meets budget on target devices (VSM or fallback).

### Performance
- [ ] A real-device benchmark matrix and baseline exist.
- [ ] CI blocks regressions in frame time/draw calls/build size.
- [ ] Textures are mostly KTX2, few, with no main-thread decode hitches.
- [ ] The level is a merged mesh under the triangle budget, with no unnecessary LOD.
- [ ] Mobile hits 60fps (or has an explicit 30fps tier).
- [ ] First load/transition/respawn has no obvious hitch.

### Build size
- [ ] Full build <20MB (or the project target), with 10% headroom.
- [ ] The asset budget is tracked per item and checked in the build.
- [ ] JS size is controlled; no duplicate dependencies/large libraries.
- [ ] Audio/fonts/atlases are compressed.

### Launch
- [ ] Static deployment + CDN + cache policy.
- [ ] Multiplayer has a fallback/off switch and works on weak networks.
- [ ] iOS/Android/main desktop browsers pass.
- [ ] Fallback pages exist for load failure/WebGPU failure/network errors.
- [ ] Monitoring and a fast-fix process are ready.

---

## 11. Anti-patterns

1. **Treating 20MB as a final compression pass.** It is a scope/art/pipeline problem.
2. **One material per object.** Draw calls explode; merge/atlas/uber shader first.
3. **Lots of PNG/JPG textures.** Main-thread decode hitches; use KTX2 and use fewer.
4. **Complex LOD for a single level.** Merging + culling is often simpler and better.
5. **Baking enormous shadow maps.** Blurry or memory-heavy; consider VSM or local dynamic shadows.
6. **High-frequency positions over TCP/WebSocket.** Head-of-line blocking; use WebTransport datagrams.
7. **Testing only desktop Chrome.** Mobile is the constraint; real devices, weak networks, low-end hardware.
8. **Stacking content before optimizing.** Design architecture and pipeline for the budget from day one.
9. **Treating auto-tricks as "cheating."** They are performance/accessibility design; explain and control them.
10. **Only one mobile input scheme.** Support both swipes and buttons.
11. **No benchmark baseline.** You cannot tell whether an optimization worked.
12. **WebGPU-only dogma.** Prepare a WebGL/fallback path and decide by audience.

---

## 12. Deliverable templates

Create these files at the start of the project:

### `GAME_BRIEF.md`
- One-sentence pitch
- Core 30-second loop
- Target platforms/frame rate/download budget
- Three art references + three keywords
- Content list (levels/quests/challenges/secrets/social)
- Success metric
- Explicit "not doing" list

### `TECH_PLAN.md`
- Rendering/physics/network/audio/UI choices
- Risks and fallbacks for each choice
- Performance budget table
- Benchmark matrix
- Spike plan for key risks (VSM/WebGPU/WebTransport)

### `ASSET_BUDGET.md`
- Budget by category (level/characters/JS/textures/audio/fonts/other)
- Owner/current size/limit per item
- Automated build check
- Compare against the case's 18.4MB distribution (reference only, do not copy)

### `BENCHMARK.md`
- Device/browser/resolution/quality/scenario matrix
- Metric definitions (p50/p95/p99, GPU/CPU, draw calls, VRAM)
- Baseline and regression thresholds
- Real-device lab instructions
- Agent/CI automation flow

### `LAUNCH.md`
- Deployment/CDN/cache
- Loading/failure fallbacks
- Mobile QA checklist
- Monitoring metrics
- Post-launch fix/live-ops process

---

## References

- Case study and sources: `references/bfcm-skate-2026-case-study.md`
- Game: https://bfcm.shop/skate
- Author thread: https://x.com/pushmatrix/status/2128134410180448618
- Asset distribution: https://x.com/pushmatrix/status/2128258280438833576

> Note: the frame rates, build sizes, and timings in the tweets are the author's reported case data, not universal guarantees. Treat them as feasibility evidence and budget references, then re-measure on your own devices and content.
