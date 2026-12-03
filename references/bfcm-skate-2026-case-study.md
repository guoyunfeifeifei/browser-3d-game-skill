# Case Study: Shopify 2026 BFCM Skate Game

## Metadata

- **Author:** Daniel Beauchamp ([@pushmatrix](https://x.com/pushmatrix)), Distinguished Engineer at Shopify
- **Thread:** [2128134410180448618](https://x.com/pushmatrix/status/2128134410180448618), 2026-12-02
- **Game:** [bfcm.shop/skate](https://bfcm.shop/skate)
- **Context:** Part of Shopify's 2026 live BFCM globe; an annual Black Friday interactive project. The previous year was a pinball game.
- **Timeline:** 3 months
- **Team:** Small team; 3D assets made by hand. Collaborators include @Der_Kevin (skate physics), @letkma (level), @mjepezz (characters/animation), @maca_graphics (details), @athlndr (design), and j3n2000 (music).
- **Key data:** 4K 120fps in the browser (the author did not specify the device), <20MB, mobile support, <500k triangles for the level, 300+ level versions, 170+ countries playing.

> Note: the frame rates, build sizes, and timings below are the author's reported case data, not universal guarantees.

---

## One-sentence summary

Extreme download and performance constraints forced a "single level, strong style, low skill floor, high spectacle" browser 3D game: toon art lowered rendering cost, a procedural uber shader reduced textures and draw calls, merged meshes removed LODs, a custom VSM delivered hard shadows, trajectory prediction and auto-tricks delivered flow, WebTransport provided lightweight multiplayer, and real-device benchmarks plus an agent loop turned optimization into a pipeline.

---

## Thread overview

| # | Topic | Key content | Link |
|---|---|---|---|
| 1 | Overview | <20MB, 4K120, mobile, 3 months, handmade 3D assets | [Link](https://x.com/pushmatrix/status/2128134410180448618) |
| 2 | Stack | three.js + R3F v10 alpha + WebGPU + Rapier + capsule | [Link](https://x.com/pushmatrix/status/2128134412369891348) |
| 3 | Feel | WASD + Space; trajectory prediction; auto-tricks | [Link](https://x.com/pushmatrix/status/2128134415259676677) |
| 4 | Materials | Uber shader; procedural patterns; Blender plugin; triplanar | [Link](https://x.com/pushmatrix/status/2128134419412381961) |
| 5 | Textures | Almost no textures; a few KTX2; avoid PNG decode hitches | [Link](https://x.com/pushmatrix/status/2128134421886705670) |
| 6 | Level | 300+ versions; <500k tris; one giant merged mesh; no LOD | [Link](https://x.com/pushmatrix/status/2128134424911102195) |
| 7 | Outlines | Outline pass; thickness + uneven wobble; distance fade; SMAA | [Link](https://x.com/pushmatrix/status/2128134427230298143) |
| 8 | Shadows | Custom Virtual Shadow Mapping; compute; 0.1ms desktop / 1ms mobile | [Link](https://x.com/pushmatrix/status/2128134429767794828) |
| 9 | Characters | Head/top/bottom/shoes merged into one skinned mesh at runtime; ~0.15ms | [Link](https://x.com/pushmatrix/status/2128134433207439498) |
| 10 | IK | Procedural lean/crouch layered on base animations | [Link](https://x.com/pushmatrix/status/2128134437288484875) |
| 11 | Details | Vertex-shader wind; ropes sway while grinding | [Link](https://x.com/pushmatrix/status/2128134439817376060) |
| 12 | Benchmarking | Multiple phones always connected; agents loop to trim/combine shaders | [Link](https://x.com/pushmatrix/status/2128134442552369293) |
| 13 | Billboards | All billboards share one shader; no render textures; post-process transition | [Link](https://x.com/pushmatrix/status/2128134445106434498) |
| 14 | HDR | WebGPU HDR; brighter sun/glows/data arcs | [Link](https://x.com/pushmatrix/status/2128134447325176251) |
| 15 | Music | Custom tracks with j3n2000 | [Link](https://x.com/pushmatrix/status/2128134450257297508) |
| 16 | Multiplayer | WebTransport + relay; UDP; country flags; 170+ countries | [Link](https://x.com/pushmatrix/status/2128134452710633828) |
| 17 | Wrap-up | Future deep dives; game link | [Link](https://x.com/pushmatrix/status/2128134455651119584) |

---

## Tweet-by-tweet breakdown

### 1. Overview: constraints first

> "This skate game runs in the browser at 4K 120fps. It's under 20MB and supports mobile too! We spent 3 months making it, with all 3D assets created by hand."

**Breakdown:**

- Four constraints hold at once: 4K/120, <20MB, mobile, and 3 months. They were design inputs at kickoff, not late optimization targets.
- "All 3D assets created by hand" emphasizes handmade low-poly assets plus procedural materials as the key to size and style. It does not mean the team used no AI tools at all, but the asset pipeline was hand-authored.
- This is a **marketing experience**, not a commercial game: the goal is a short, high-density brand experience, not 20 hours of content.

**Transferable:** Put the "four non-negotiable numbers" in the brief before discussing gameplay. Harder constraints produce clearer scope.

### 2. Stack: React can do 120fps too

> "The base is three.js and r3f v10 alpha. That's right, it's a React app! We're using the new WebGPU renderer and it works great. Rapier is used as the physics engine with a capsule as the collider."

**Breakdown:**

- three.js handles rendering; R3F turns the scene graph into React components; the WebGPU renderer provides compute/HDR capabilities.
- Rapier + capsule: arcade feel does not need full-body collision; a capsule is stable and cheap.
- R3F v10 alpha is a risk. Adopt it only if the team has graphics/React experience and can absorb API changes.

**Transferable:** React owns structure and low-frequency UI; per-frame logic mutates three.js objects directly. Do not put game state in React state.

### 3. Feel: make the player look strong

> "We worked closely with skate physics pro @Der_Kevin to get the feel just right. We wanted the controls as intuitive as possible. WASD = move, Space = jump. To get the best flow, we do trajectory prediction to make you land on the optimal spot, and automatically play sweet tricks."

**Breakdown:**

- Minimal input: WASD + Space. No complex combos.
- Trajectory prediction is not a decorative arc; it participates in landing: predict the point, choose the optimal point, put the player there.
- Auto-tricks turn input into performance: the player does not need a move list to see cool actions.
- Work with a domain expert, not programmer intuition alone.

**Transferable:** If the selling point is "flow" or "looking cool," raise failure tolerance and automate the spectacle. If the game is a hardcore trick game, do the opposite. Decide the product positioning first.

### 4. Materials: one shader for the world

> "To keep draw calls low, we use an uber shader with procedural patterns. Checkerboards, woods, concrete, and more. It supports layering on grain and splotches for detail. We author these in Blender with a custom plugin. Many surfaces have no UVs and use triplanar mapping."

**Breakdown:**

- An uber shader is one large configurable shader that distinguishes materials by pattern ID/parameters, not one shader per material.
- Procedural patterns replace textures: checkerboard, wood, concrete, tile; layer grain/splotch to break repetition.
- Many surfaces have no UVs; triplanar mapping (three projections in world space) saves UV work and textures.
- A custom Blender plugin lets artists tune/preview/export parameters in the DCC; runtime receives only a few uniforms.

**Transferable:** Ask "can this material be procedural + vertex color?" If yes, do not open a texture. Turn "material authoring" into "parameter authoring."

### 5. Textures: few and precise, KTX2

> "There's hardly any textures. This keeps the download small. The few textures we do have use KTX2 compression to prevent hitches on load and to lower VRAM usage. Watch how loading a png texture blocks the render thread, while KTX2 does not."

**Breakdown:**

- Textures are not the main build-size driver; in the case, "other world/UI textures" were only 11%.
- KTX2 is a GPU-compressed format: no main-thread decode, no load hitch, lower VRAM.
- KTX2 has tooling/decoder cost (the decoder was 0.26MB); use it only for the few textures that need it.

**Transferable:** Do not use KTX2 as an excuse to ship more textures. Reduce the count first, then compress what remains.

### 6. Level: 300 versions, one mesh

> "We went through a ton of iterations on the level itself. Over 300 versions were handmade by @letkma. It's under 500k triangles and is mostly one giant merged mesh without LODs. All assets get a simplified toon shader."

**Breakdown:**

- The level is the largest asset (7.30MB, 40%) and the part most worth iterating.
- 300+ versions means the pipeline must support fast edit/export/playtest; otherwise it is impossible.
- One giant merged mesh + no LOD works because the level is single, the camera is constrained, and the geometry is static; frustum/sector culling is enough.
- Collision and rendering are separate; collision uses simplified data.

**Transferable:** If the level is static, single-region, and camera-controlled, prefer merging + culling over complex LOD. Do not copy this to an open world.

### 7. Outlines: the hand-drawn trio

> "To achieve the hand-drawn look, we add an outline pass with thickness and a subtle uneven wobble. The ink fades out in the distance so faraway details don't turn into noise. SMAA smooths out the jagged edges."

**Breakdown:**

- The outline is not constant thickness: thickness variation + slight wobble make it feel hand-drawn.
- Distance fade prevents dense distant lines from becoming noise/flicker.
- SMAA is cheaper than MSAA and suits a post-processing pipeline.

**Transferable:** The "texture" of a stylized render often comes from 2-3 small details (wobble, distance fade, color grade), not a full PBR stack.

### 8. Shadows: VSM for hard shadows

> "Hard shadows sell the toon look, but baking meant huge or blurry textures. Cascaded shadow maps were too costly for mobile. So we implemented Virtual Shadow Mapping. The world is split onto a huge virtual grid of tiny tiles. WebGPU compute shaders inspect what the camera sees, render only the newly visible tiles on demand, and cache them on the GPU. It's wild the level of detail we were able to preserve, and it costs 0.1ms on desktop and 1ms on mobile."

**Breakdown:**

- Hard shadows are core to the toon style; they cannot be replaced by soft/no shadows for performance.
- Baking: huge or blurry textures. CSM: too expensive on mobile.
- VSM: virtual tiles + compute visibility + on-demand rendering + GPU cache.
- Very low cost (0.1ms/1ms), but high implementation complexity.

**Transferable:** Identify the visual element that cannot be compromised, then design dedicated tech for it. VSM only suits teams with graphics engineering experience and a style where shadows are core; otherwise use baking + local dynamic shadows.

### 9. Characters: runtime skinned-mesh merge

> "All characters and animations were modeled by @mjepezz. To keep draw calls down, we merge the head, top, bottom, and shoes into a single skinned mesh on the fly (~0.15ms)."

**Breakdown:**

- Modular characters (head/top/bottom/shoes) would normally create multiple draw calls; merge them at runtime.
- Shared skeleton/animation; atlas the materials; cache by outfit.
- 0.15ms means the merge is cheap enough to do at spawn/outfit change.

**Transferable:** Do not accept "multiple meshes" as natural for a character customization system; make merging part of the pipeline, not an optimization patch.

### 10. IK: procedural layering

> "Characters also use inverse kinematics to add more dynamism to the animations. Leaning left/right and crouching can all be added procedurally to base animations. It makes quite a difference to feel!"

**Breakdown:**

- No extra animation assets: procedural IK layers lean/crouch on top of the base animation.
- Modify only a few bones; avoid full-body IK cost and jitter.
- High feel improvement at low cost.

**Transferable:** Start with "base animation + procedural layers" before expensive mocap or a huge animation library.

### 11. Details: vertex-shader secondary motion

> "It's all about the details. Like using vertex shaders to simulate wind going through clothes & leaves, or having ropes sway back and forth when grinding them."

**Breakdown:**

- Cloth/leaves wind: vertex shader, no physics/skeleton.
- Rope sway: a simple sway triggered while grinding; no rope simulation.
- These details make the world feel alive without adding draw calls/CPU work.

**Transferable:** Prefer vertex shaders/simple sine waves for secondary motion; do not simulate physics. Players perceive motion, not realism.

### 12. Benchmarking: multiple phones + agent loop

> "This is my favourite part. To make sure the game was as optimized as possible, I had multiple phones hooked up at all times constantly benchmarking. Agents would run on a loop to identify where to trim & combine shaders while keeping memory low."

**Breakdown:**

- Performance is continuous benchmarking, not a one-time pre-launch pass.
- Multiple real phones always connected: different GPUs/memory/screens.
- "Agents" loop to find shaders that can be trimmed/combined while watching memory.
- This is a performance-engineering + automation workflow, not a single trick.

**Transferable:** Build a baseline + CI budget; let agents read traces and propose optimization PRs for human review. Optimization without a baseline is guessing.

### 13. Billboards: one shader, zero render textures

> "The world has various billboards throughout visualizing Shopify's Black Friday data. These all share a single shader! There's no render textures. There's also a really sweet post processing effect to get back to the dashboard."

**Breakdown:**

- All billboards share one shader; data arrives via uniforms/instance attributes.
- No render texture for UI: saves an RT + sampling + synchronization.
- A post-processing transition returns to the dashboard instead of loading a new page.

**Transferable:** Prefer procedural/shared shaders for in-world UI/data visualization; render textures are expensive, not the default.

### 14. HDR: the WebGPU advantage

> "One benefit of WebGPU is being able to use High Dynamic Range. That meant a brighter sun, more beautiful glows, and arcs that really stood out on our dashboard."

**Breakdown:**

- HDR framebuffer + tone mapping + bloom make highlights/neon/data arcs brighter.
- This is one of WebGPU's visual advantages over WebGL.
- Handle color space/tonemap correctly or the image looks gray/blown out.

**Transferable:** If you choose WebGPU, do not treat it as "faster WebGL"; use compute/HDR for differentiation.

### 15. Music: custom soundtrack

> "Of course we needed to have a bangin' soundtrack to go with this game. We ended up working with the amazing j3n2000 to make a custom set of tracks. B-F-C-M has been stuck in my head all week."

**Breakdown:**

- Custom music is a brand memory hook; more distinctive than a generic library.
- Music/SFX are part of the budget (the case's SFX were 1.05MB, 6%).
- Handle loops, fades, and mobile autoplay.

**Transferable:** Treat audio as content, not a patch; lock the direction early and reserve budget.

### 16. Multiplayer: WebTransport + relay

> "Player positions are broadcast to a relay server using the new WebTransport API. Sending UDP packets seemed better for a fast paced skate game. We added flags at the last minute, and it's so cool seeing all the people around the world playing it. Over 170 countries so far!"

**Breakdown:**

- Sync positions only (+ facing/state); the relay does no authoritative physics.
- WebTransport datagrams = UDP semantics, avoiding TCP head-of-line blocking.
- Country flags are a cheap social hook; adding them late still created a global community feel.
- 170+ countries suggests good distribution/localization/network coverage.

**Transferable:** Start multiplayer with presence, not authoritative sync. Flags/ghosts/leaderboards are the highest-value social layer for the cost.

### 17. Wrap-up: the tech thread is also a product

> "This thread only scratches the surface of our dev process, and we're planning on deep diving into more parts over the coming weeks. Let me know what you'd like to hear more of!"

**Breakdown:**

- The tech breakdown is marketing: it attracts developers, builds the brand, and helps recruiting.
- The author kept replying with asset distribution, the hidden level, mobile input, and other details.
- "Future deep dives" show the team treats technical communication as ongoing content.

**Transferable:** Publish a post-launch technical retrospective/thread; it is both external marketing and internal documentation.

---

## Author replies: what they added

| Reply to | Author's words | Context | Production takeaway |
|---|---|---|---|
| @tomcoustols | "Nope. We spray painted select Shopify partners around the scene!" | The commenter saw a @bot face and guessed AI was used to develop part of the game | The "robot" in the scene is a painted brand partner, not AI development; brand placement does not interrupt play |
| @architechpro | "There's a secret level when you do all challenges and quests" | The commenter had completed 8/8 quests | Completion reward: a hidden level (Atlantis) |
| @jrlgs | "Very little. Here's the distribution of assets:" | The commenter asked how much of the 20MB was textures | Textures are a small share; level/characters/JS dominate (see asset table) |
| @sizem_re | "Yep! As long as it's only front end code you can run anything on it" | The commenter asked whether it can run on a Shopify-hosted site | Pure front-end can be hosted on Shopify; realtime services deploy separately |
| @jarod_monaco | "https://bfcm.shop/skate" | The commenter asked where to play | Game entry point |
| @Roborexx1 | "Have you discovered Atlantis yet? Complete all quests and challenges." | The commenter wanted to go out of bounds | The hidden level rewards exploration/completion |
| @skatelabshq | "I got good news for you. It supports both. Try it out!" | The commenter asked whether mobile tricks are swipes or buttons | Both input schemes are supported; do not force one |
| @ishuagra02 | "Shopify has been making games for some time! ..." | The commenter was surprised Shopify makes games | Annual tradition; last year was a pinball game; tech/team can be reused |
| @hyeokStory | "meshopt compression for meshes & procedural textures are the secret to a long and health life" | The commenter was amazed by <20MB | Two core tools: meshopt + procedural textures |
| @ReidBKimball | "It's part of our yearly tradition of over the top Black Friday visualizations. Last year was a pinball game" | The commenter asked why Shopify made it | Annual brand project, not a one-off experiment |
| @ReidBKimball | Quote of @tobi's "why-the-hell-nots" | The commenter asked about the reason | Creative culture: allow "why not?" experiments |
| @marcel_wiessler | "Can't wait for you to dissect it with needle tools" | The commenter praised it and said they would dissect it | Community teardowns are part of the outreach |
| @hopkinschris | "We figured the web deserved a jet set radio inspired game!" | The commenter said "Jet Set Radio vibes" | A clear visual/mood reference aligns the team |
| @ben_throop | "Kevin is incredible. I got tired of him never releasing prototypes so I had to pay him to" | The commenter praised the @Der_Kevin collaboration | Find a domain expert and outsource "feel" to the person who knows it best |
| @dangreenheck | "This is the way" | The commenter showed a headless multi-device/browser/resolution/quality test lab | The author endorses the benchmark-matrix approach (note: that lab is the commenter's project, not the skate game itself) |

---

## Asset distribution (from the author's reply)

| Asset category | Download size | Share |
|---|---:|---:|
| Beach level — beach.glb | 7.30 MB | 40% |
| Wearable models + clothing textures | 2.74 MB | 15% |
| JavaScript, including physics/rendering | 2.23 MB | 12% |
| Other world/UI textures and images | 2.05 MB | 11% |
| Sound effects | 1.05 MB | 6% |
| Other data: ivy, lighting, dashboard recordings, loader | 0.91 MB | 5% |
| NPC models | 0.80 MB | 4% |
| Rider model + animations | 0.75 MB | 4% |
| KTX2 texture decoder | 0.26 MB | 1% |
| Prop models | 0.13 MB | <1% |
| Fonts + CSS | 0.12 MB | <1% |
| **Total** | **~18.4 MB** | **100%** |

Source: [author reply to @jrlgs](https://x.com/pushmatrix/status/2128258280438833576)

**How to read it:**

- Level 40%: a single level still needs a real asset budget; merge + meshopt.
- Character-related 23% (clothing 15 + NPC 4 + rider 4): modular + atlas + merge.
- JS 12%: React/three/Rapier/game logic; tree-shake/code split.
- World/UI textures 11% (clothing textures another 15%): procedural materials kept environment textures very low.
- Audio 6%: custom music + SFX, still controllable.
- Total 18.4MB: only 1.6MB (~8%) of headroom under 20MB, so the budget was genuinely managed to the limit; new projects should keep 10%+.

---

## Stack overview

| Layer | Choice | Notes |
|---|---|---|
| App | React + @react-three/fiber v10 alpha | Pin versions; R3F alpha carries API-change risk |
| Rendering | three.js WebGPU renderer | Compute/HDR; prepare a WebGL fallback |
| Physics | Rapier + capsule | Arcade feel; fixed timestep |
| Geometry | glTF + meshopt | Merge static meshes; compress |
| Textures | KTX2/Basis | Few; avoid main-thread decode |
| Shadows | Custom VSM (WebGPU compute) | 0.1ms desktop / 1ms mobile; high complexity |
| Post | Outline + SMAA + bloom/tonemap | HDR |
| Multiplayer | WebTransport datagrams + relay | UDP semantics; WebSocket fallback |
| Audio | Custom soundtrack + Web Audio | Autoplay policy |
| UI | DOM overlay + in-world billboards | Accessible text; one billboard shader |
| Deployment | Pure front-end + CDN | Can run on Shopify and similar hosts |

---

## 10 transferable principles

1. **Constraints first:** lock four non-negotiable numbers (build size, frame rate, devices, timeline) before gameplay.
2. **Style = performance strategy:** toon/flat/hard shadows/low-poly is not "cheap"; it is coherent.
3. **One shader for the world:** uber shader + procedural + triplanar reduces materials/draw calls/textures.
4. **Merge when possible:** static level, character modules, billboard shader.
5. **Do not default to LOD/baking/render textures:** ask whether the scene really needs them.
6. **Feel through assists:** trajectory prediction, landing assist, auto-tricks make the player look strong.
7. **Domain expert > parameter guessing:** find someone who truly knows the sport/action.
8. **Performance is a pipeline:** real-device matrix + baseline + CI + agent loop.
9. **Multiplayer starts with presence:** positions/flags/ghosts, not authoritative physics.
10. **The tech retrospective is also a product:** threads/videos/docs build brand and team influence.

---

## 5 things not to copy

1. **WebGPU-only:** check audience/browser share; prepare a WebGL fallback.
2. **Custom VSM:** only if shadows are core to the style and you have graphics engineering capacity; otherwise bake/CSM.
3. **R3F v10 alpha:** evaluate API stability for production; pin versions and keep a migration plan.
4. **One giant merged mesh + no LOD:** only for static, single-region, camera-constrained levels; do not use it for open worlds.
5. **3 months/20MB:** these are the case team/project's results, not a general promise; recalculate for your team and content.

---

## Open questions

- What desktop GPU/browser was used for 4K 120fps? What are the actual mobile frame rate/resolution?
- How does it degrade on browsers/devices without WebGPU? Is there a WebGL path?
- What resolution/tile configuration produced the 1ms mobile VSM number? Any artifacts?
- What send rate, interpolation/extrapolation, and failure handling does the WebTransport relay use?
- What toolchain supported 300+ level versions? What is the Blender plugin export format?
- How does the auto-trick system score/select animations? Does player input affect it?
- Is 18.4MB pre- or post-compression? What does it become with Brotli/gzip?
- What are the exact mobile swipe/button layouts and tutorial?

> These are good topics for future deep dives/technical talks.

---

## Sources

- Main thread: [2128134410180448618](https://x.com/pushmatrix/status/2128134410180448618)
- Asset distribution reply: [2128258280438833576](https://x.com/pushmatrix/status/2128258280438833576)
- Game: [bfcm.shop/skate](https://bfcm.shop/skate)
- Author: [x.com/pushmatrix](https://x.com/pushmatrix)
