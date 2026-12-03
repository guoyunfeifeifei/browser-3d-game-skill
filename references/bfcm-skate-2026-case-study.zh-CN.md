# 案例拆解：Shopify 2026 BFCM 滑板游戏

[English](bfcm-skate-2026-case-study.md) | **简体中文**

## 元信息

- **作者**：Daniel Beauchamp（[@pushmatrix](https://x.com/pushmatrix)），Shopify Distinguished Engineer
- **线程**：[2128134410180448618](https://x.com/pushmatrix/status/2128134410180448618)，2026-12-02
- **游戏**：[bfcm.shop/skate](https://bfcm.shop/skate)
- **背景**：Shopify 2026 直播 BFCM globe 的一部分；年度 Black Friday 互动项目，前一年是弹珠游戏
- **周期**：3 个月
- **团队**：小团队；3D 资产手工制作；合作者包括 @Der_Kevin（滑板物理）、@letkma（关卡）、@mjepezz（角色/动画）、@maca_graphics（细节）、@athlndr（设计）、j3n2000（音乐）
- **核心数据**：浏览器 4K 120fps（作者未限定设备）、<20MB、支持移动端、关卡 <500k 三角形、300+ 关卡版本、170+ 国家玩家

> 说明：以下帧率/包体/耗时均为作者自述的案例数据，不是通用保证。

---

## 一句话总结

用**极端的包体和性能约束**倒逼出一个“单关卡、强风格、低门槛、高观赏性”的浏览器 3D 游戏：用 toon 美术降低渲染成本，用程序化 uber shader 减少贴图和 draw call，用合并网格消除 LOD，用自研 VSM 换硬阴影，用轨迹预测和自动技巧换取流畅感，用 WebTransport 做轻量联机，用真实设备 benchmark + agent 循环把优化变成流水线。

---

## 线程全景

| # | 主题 | 关键内容 | 链接 |
|---|---|---|---|
| 1 | 概览 | <20MB、4K120、移动端、3 个月、手工 3D 资产 | [链接](https://x.com/pushmatrix/status/2128134410180448618) |
| 2 | 技术栈 | three.js + R3F v10 alpha + WebGPU + Rapier + capsule | [链接](https://x.com/pushmatrix/status/2128134412369891348) |
| 3 | 手感 | WASD + Space；轨迹预测；自动技巧 | [链接](https://x.com/pushmatrix/status/2128134415259676677) |
| 4 | 材质 | uber shader；程序化图案；Blender 插件；triplanar | [链接](https://x.com/pushmatrix/status/2128134419412381961) |
| 5 | 纹理 | 几乎没有贴图；少量 KTX2；避免 PNG 解码卡顿 | [链接](https://x.com/pushmatrix/status/2128134421886705670) |
| 6 | 关卡 | 300+ 版本；<500k tris；一个巨大合并 mesh；无 LOD | [链接](https://x.com/pushmatrix/status/2128134424911102195) |
| 7 | 轮廓 | outline pass；厚度 + 不均匀抖动；远处淡出；SMAA | [链接](https://x.com/pushmatrix/status/2128134427230298143) |
| 8 | 阴影 | 自研 Virtual Shadow Mapping；compute；0.1ms 桌面 / 1ms 移动 | [链接](https://x.com/pushmatrix/status/2128134429767794828) |
| 9 | 角色 | 头/上衣/裤子/鞋运行时合并成 1 个 skinned mesh；~0.15ms | [链接](https://x.com/pushmatrix/status/2128134433207439498) |
| 10 | IK | 程序化左右倾斜/下蹲，叠加在基础动画上 | [链接](https://x.com/pushmatrix/status/2128134437288484875) |
| 11 | 细节 | 顶点 shader 风；磨轨时绳索摆动 | [链接](https://x.com/pushmatrix/status/2128134439817376060) |
| 12 | 基准 | 多台手机常连；agents 循环 trim/combine shaders | [链接](https://x.com/pushmatrix/status/2128134442552369293) |
| 13 | Billboard | 所有 billboard 共用一个 shader；无 render texture；后处理转场 | [链接](https://x.com/pushmatrix/status/2128134445106434498) |
| 14 | HDR | WebGPU HDR；更亮的太阳/辉光/数据弧线 | [链接](https://x.com/pushmatrix/status/2128134447325176251) |
| 15 | 音乐 | 与 j3n2000 定制 tracks | [链接](https://x.com/pushmatrix/status/2128134450257297508) |
| 16 | 联机 | WebTransport + relay；UDP；国家旗帜；170+ 国家 | [链接](https://x.com/pushmatrix/status/2128134452710633828) |
| 17 | 收尾 | 后续 deep dive；游戏链接 | [链接](https://x.com/pushmatrix/status/2128134455651119584) |

---

## 逐条拆解

### 1. 概览：约束先行

> "This skate game runs in the browser at 4K 120fps. It's under 20MB and supports mobile too! We spent 3 months making it, with all 3D assets created by hand."

**拆解**：

- 四个约束同时成立：4K/120、<20MB、移动端、3 个月。它们不是后期优化目标，而是立项时的设计输入。
- “all 3D assets created by hand” 强调手工低模 + 程序化材质是控制包体和风格的关键；这不等于团队完全没有用 AI 工具，但资产管线以手工为主。
- 这是一个**营销体验**，不是商业游戏：目标不是 20 小时内容，而是短时、高密度的品牌体验。

**可迁移**：先把“不可妥协的 4 个数字”写进 brief，再讨论玩法。约束越硬，范围越清晰。

### 2. 技术栈：React 也能做 120fps 游戏

> "The base is three.js and r3f v10 alpha. That's right, it's a React app! We're using the new WebGPU renderer and it works great. Rapier is used as the physics engine with a capsule as the collider."

**拆解**：

- three.js 负责底层渲染；R3F 把场景图变成 React 组件；WebGPU renderer 提供 compute/HDR 等能力。
- Rapier + capsule：街机手感不需要完整人体碰撞；胶囊体足够稳定、便宜。
- R3F v10 alpha 是风险选择；采用前要确认团队有图形/React 经验，并能承受 API 变动。

**可迁移**：React 只做结构和低频 UI；每帧逻辑直接改 three 对象。不要把游戏状态放进 React state。

### 3. 手感：让玩家“看起来很强”

> "We worked closely with skate physics pro @Der_Kevin to get the feel just right. We wanted the controls as intuitive as possible. WASD = move, Space = jump. To get the best flow, we do trajectory prediction to make you land on the optimal spot, and automatically play sweet tricks."

**拆解**：

- 输入极简：WASD + Space。没有复杂组合键。
- 轨迹预测不是“辅助线”，而是直接参与落地：预测落点 → 选最优落点 → 让玩家落上去。
- 自动技巧把“操作”变成“表演”：玩家不需要记招式表，也能看到酷炫动作。
- 与领域专家合作，而不是程序员自嗨。

**可迁移**：如果你的游戏卖点是“流畅/帅气”，就把失败容忍度做高，把表演自动化；如果是硬核技巧游戏，则相反。先明确产品定位。

### 4. 材质：一个 shader 画世界

> "To keep draw calls low, we use an uber shader with procedural patterns. Checkerboards, woods, concrete, and more. It supports layering on grain and splotches for detail. We author these in Blender with a custom plugin. Many surfaces have no UVs and use triplanar mapping."

**拆解**：

- “uber shader” = 一个巨大的、可配置的 shader，用 pattern ID/参数区分材质，而不是每个材质一个 shader。
- 程序化图案替代贴图：棋盘格、木纹、混凝土、瓷砖；再叠 grain/splotch 打破重复。
- 很多表面没有 UV，直接 triplanar（世界坐标三向投影），省 UV 制作和贴图。
- Blender 自定义插件让美术在 DCC 里调参数、预览、导出；运行时只传少量 uniform。

**可迁移**：先问“这个材质能不能用程序化 + 顶点色解决？”能，就不要开贴图。把“材质作者”变成“参数作者”。

### 5. 纹理：少而精，KTX2

> "There's hardly any textures. This keeps the download small. The few textures we do have use KTX2 compression to prevent hitches on load and to lower VRAM usage. Watch how loading a png texture blocks the render thread, while KTX2 does not."

**拆解**：

- 贴图不是包体大头；案例里“其他世界/UI 贴图”只占 11%。
- KTX2 是 GPU 压缩格式：不需要主线程解码，加载不卡，显存占用低。
- 但 KTX2 有工具链/解码器成本（案例 decoder 0.26MB）；只在少数必要贴图上用。

**可迁移**：不要用 KTX2 当“可以多放贴图”的借口。先减少贴图数量，再压缩剩下的。

### 6. 关卡：300 个版本，一个 mesh

> "We went through a ton of iterations on the level itself. Over 300 versions were handmade by @letkma. It's under 500k triangles and is mostly one giant merged mesh without LODs. All assets get a simplified toon shader."

**拆解**：

- 关卡是最大资产（7.30MB，40%），也是最值得迭代的部分。
- 300+ 版本说明管线必须支持快速修改/导出/试玩；否则不可能。
- 合并成一个巨大 mesh + 无 LOD：单关卡、相机受限、静态几何，用视锥/分区裁剪就够。
- 碰撞和渲染分离；碰撞用简化数据。

**可迁移**：如果关卡是静态、单区域、相机可控，优先合并 + 裁剪；不要为了“技术正确”上复杂 LOD。反过来，开放世界不要照抄。

### 7. 轮廓：手绘感的三件套

> "To achieve the hand-drawn look, we add an outline pass with thickness and a subtle uneven wobble. The ink fades out in the distance so faraway details don't turn into noise. SMAA smooths out the jagged edges."

**拆解**：

- 描边不是简单 constant thickness：有厚度变化 + 轻微抖动，才像手绘。
- 远处淡出：避免远处密集线条变成噪点/闪烁。
- SMAA：比 MSAA 便宜，适合后处理管线。

**可迁移**：风格化渲染的“质感”往往来自 2-3 个小细节（抖动、距离淡出、色调），而不是大而全的 PBR。

### 8. 阴影：VSM 换硬阴影

> "Hard shadows sell the toon look, but baking meant huge or blurry textures. Cascaded shadow maps were too costly for mobile. So we implemented Virtual Shadow Mapping. The world is split onto a huge virtual grid of tiny tiles. WebGPU compute shaders inspect what the camera sees, render only the newly visible tiles on demand, and cache them on the GPU. It's wild the level of detail we were able to preserve, and it costs 0.1ms on desktop and 1ms on mobile."

**拆解**：

- 硬阴影是 toon 风格的核心，不能为了性能改成软阴影/无阴影。
- 烘焙：纹理巨大或模糊；CSM：移动端太贵。
- VSM：虚拟瓦片 + compute 可见性 + 按需渲染 + GPU 缓存。
- 成本极低（0.1ms/1ms），但实现复杂度高。

**可迁移**：先明确“哪个视觉元素不可妥协”，再为它设计专用技术。VSM 只适合有图形工程能力、且阴影是风格核心的项目；否则用烘焙 + 局部动态。

### 9. 角色：运行时合并 skinned mesh

> "All characters and animations were modeled by @mjepezz. To keep draw calls down, we merge the head, top, bottom, and shoes into a single skinned mesh on the fly (~0.15ms)."

**拆解**：

- 模块化角色（头/上衣/裤子/鞋）本来会产生多个 draw call；运行时合并成一个。
- 共享骨架/动画；图集合并材质；按服装组合缓存。
- 0.15ms 说明合并成本很低，可以放在生成/换装时做。

**可迁移**：角色换装系统不要天然接受“多 mesh”；把“合并”作为管线的一部分，而不是优化阶段的补丁。

### 10. IK：程序化叠加

> "Characters also use inverse kinematics to add more dynamism to the animations. Leaning left/right and crouching can all be added procedurally to base animations. It makes quite a difference to feel!"

**拆解**：

- 不增加动画资源，靠程序化 IK 叠加倾斜/下蹲。
- 只改少量骨骼，避免全身体 IK 成本和抖动。
- 对“感觉”的提升很大，成本低。

**可迁移**：先做“基础动画 + 程序化叠加”，再考虑昂贵的动捕/大量动画。

### 11. 细节：顶点 shader 做次级运动

> "It's all about the details. Like using vertex shaders to simulate wind going through clothes & leaves, or having ropes sway back and forth when grinding them."

**拆解**：

- 布料/树叶风：顶点 shader，不需要物理/骨骼。
- 绳索摆动：磨轨时触发简单摆动，不需要绳索模拟。
- 这些细节让世界“活”，但不增加 draw call/CPU。

**可迁移**：次级运动优先用顶点 shader/简单正弦，不要上物理。玩家感知的是“动”，不是“真实”。

### 12. 基准：多台手机 + agent 循环

> "This is my favourite part. To make sure the game was as optimized as possible, I had multiple phones hooked up at all times constantly benchmarking. Agents would run on a loop to identify where to trim & combine shaders while keeping memory low."

**拆解**：

- 性能不是上线前一次优化，而是持续基准。
- 多台真机常连：覆盖不同 GPU/内存/屏幕。
- “Agents” 循环找可 trim/combine 的 shader，同时盯内存。
- 这是一种“性能工程 + 自动化”的工作流，不是单点技巧。

**可迁移**：建立 baseline + CI 预算；让 agent 读 trace、提优化 PR，人类 review。没有 baseline 的优化都是猜。

### 13. Billboard：一个 shader，零 render texture

> "The world has various billboards throughout visualizing Shopify's Black Friday data. These all share a single shader! There's no render textures. There's also a really sweet post processing effect to get back to the dashboard."

**拆解**：

- 所有 billboard 共用一个 shader；数据走 uniform/instance attribute。
- 不用 render texture 把 UI 渲染到场景：省一次 RT + 采样 + 同步。
- 后处理转场回到 dashboard，而不是加载新页面。

**可迁移**：场景内 UI/数据可视化优先程序化/共享 shader；render texture 是昂贵方案，不是默认方案。

### 14. HDR：WebGPU 的红利

> "One benefit of WebGPU is being able to use High Dynamic Range. That meant a brighter sun, more beautiful glows, and arcs that really stood out on our dashboard."

**拆解**：

- HDR framebuffer + tone mapping + bloom，让高光/霓虹/数据弧线更亮。
- 这是 WebGPU 相对 WebGL 的视觉优势之一。
- 需要正确处理 color space/tonemap，否则会灰/过曝。

**可迁移**：如果选 WebGPU，不要只把它当“更快的 WebGL”；用 compute/HDR 做差异化。

### 15. 音乐：定制 soundtrack

> "Of course we needed to have a bangin' soundtrack to go with this game. We ended up working with the amazing j3n2000 to make a custom set of tracks. B-F-C-M has been stuck in my head all week."

**拆解**：

- 定制音乐是品牌记忆点；比通用库更有辨识度。
- 音乐/音效也占预算（案例 SFX 1.05MB，6%）。
- 循环、淡入淡出、移动端自动播放策略都要处理。

**可迁移**：把音频当“内容”而不是“补丁”；早定风格，留预算。

### 16. 联机：WebTransport + relay

> "Player positions are broadcast to a relay server using the new WebTransport API. Sending UDP packets seemed better for a fast paced skate game. We added flags at the last minute, and it's so cool seeing all the people around the world playing it. Over 170 countries so far!"

**拆解**：

- 只同步位置（+朝向/状态），relay 不做权威物理。
- WebTransport datagram = UDP 语义，避免 TCP 队头阻塞。
- 国家旗帜是低成本社交钩子；最后加也能产生全球社区感。
- 170+ 国家说明分发/本地化/网络覆盖做得不错。

**可迁移**：联机从 presence 开始，不要一上来做权威同步。旗帜/幽灵/排行榜是性价比最高的社交层。

### 17. 收尾：技术线程也是产品

> "This thread only scratches the surface of our dev process, and we're planning on deep diving into more parts over the coming weeks. Let me know what you'd like to hear more of!"

**拆解**：

- 技术拆解本身就是营销：吸引开发者、建立品牌、招募人才。
- 作者在评论区继续回复，补充资产分布、隐藏关卡、移动输入等细节。
- “后续 deep dive” 说明团队把技术传播当成持续内容。

**可迁移**：上线后发一篇技术复盘/线程，既是对外营销，也是对内文档。

---

## 作者回复：补充了哪些关键信息

| 回复对象 | 作者原文 | 上下文 | 对制作的启示 |
|---|---|---|---|
| @tomcoustols | "Nope. We spray painted select Shopify partners around the scene!" | 对方看到 @bot 头像，猜是否用 AI 开发了部分游戏 | 场景里的“机器人”是品牌合作方喷绘，不是 AI 开发；品牌露出不干扰玩法 |
| @architechpro | "There's a secret level when you do all challenges and quests" | 对方已完成 8/8 quests | 完成度奖励：隐藏关卡（Atlantis） |
| @jrlgs | "Very little. Here's the distribution of assets:" | 对方问 20MB 里多少是贴图 | 贴图占比低；关卡/角色/JS 才是大头（见资产表） |
| @sizem_re | "Yep! As long as it's only front end code you can run anything on it" | 对方问能否跑在 Shopify 托管站点 | 纯前端可部署在 Shopify；实时服务独立 |
| @jarod_monaco | "https://bfcm.shop/skate" | 对方问在哪玩 | 游戏入口 |
| @Roborexx1 | "Have you discovered Atlantis yet? Complete all quests and challenges." | 对方说想越界 | 隐藏关卡是“越界/探索”的奖励 |
| @skatelabshq | "I got good news for you. It supports both. Try it out!" | 对方问移动端技巧是滑动还是按钮 | 两种输入都支持，不强迫玩家 |
| @ishuagra02 | "Shopify has been making games for some time! ..." | 对方惊讶 Shopify 做游戏 | 年度传统；前一年是弹珠游戏；技术/团队可复用 |
| @hyeokStory | "meshopt compression for meshes & procedural textures are the secret to a long and health life" | 对方惊叹 <20MB | 两个核心手段：meshopt + 程序化贴图 |
| @ReidBKimball | "It's part of our yearly tradition of over the top Black Friday visualizations. Last year was a pinball game" | 对方问为什么做这个 | 年度品牌项目；不是一次性实验 |
| @ReidBKimball | 引用 @tobi 的 "why-the-hell-nots" | 对方问做这个的原因 | 创意文化：允许“为什么不呢”的实验 |
| @marcel_wiessler | "Can't wait for you to dissect it with needle tools" | 对方称赞并说要拆解 | 社区技术拆解是传播的一部分 |
| @hopkinschris | "We figured the web deserved a jet set radio inspired game!" | 对方说“Jet Set Radio vibes” | 明确的视觉/氛围参考，帮助团队统一方向 |
| @ben_throop | "Kevin is incredible. I got tired of him never releasing prototypes so I had to pay him to" | 对方称赞与 @Der_Kevin 的合作 | 找领域专家，把“手感”外包给最懂的人 |
| @dangreenheck | "This is the way" | 对方展示 headless 多设备/多浏览器/多分辨率/多质量档测试 lab | 作者认同这种 benchmark 矩阵做法（注意：该 lab 是对方项目，不是滑板游戏本身） |

---

## 资产分布（作者回复中的图）

| 资产类别 | 下载大小 | 占比 |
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

来源：[作者回复 @jrlgs](https://x.com/pushmatrix/status/2128258280438833576)

**读法**：

- 关卡 40%：单关卡也要认真做资产预算；合并 + meshopt。
- 角色相关 23%（服装 15 + NPC 4 + rider 4）：模块化 + 图集 + 合并。
- JS 12%：React/three/Rapier/游戏逻辑；要 tree-shake/code split。
- 世界/UI 贴图 11%（服装贴图另计 15%）：程序化材质把环境贴图压到很低。
- 音频 6%：定制音乐 + 音效，仍然可控。
- 总 18.4MB：离 20MB 只有 1.6MB（~8%）余量，说明预算是真按上限做的；新项目建议留 10% 以上。

---

## 技术栈总览

| 层 | 选择 | 备注 |
|---|---|---|
| 应用 | React + @react-three/fiber v10 alpha | 锁版本；R3F alpha 有 API 变动风险 |
| 渲染 | three.js WebGPU renderer | compute/HDR；准备 WebGL 降级 |
| 物理 | Rapier + capsule | 街机手感；固定时间步 |
| 几何 | glTF + meshopt | 合并静态 mesh；压缩 |
| 纹理 | KTX2/Basis | 少量；避免主线程解码 |
| 阴影 | 自研 VSM（WebGPU compute） | 0.1ms 桌面 / 1ms 移动；高复杂度 |
| 后处理 | outline + SMAA + bloom/tonemap | HDR |
| 联机 | WebTransport datagrams + relay | UDP 语义；WebSocket 降级 |
| 音频 | 定制音乐 + Web Audio | 自动播放策略 |
| UI | DOM overlay + 场景 billboard | 文本可访问；billboard 单 shader |
| 部署 | 纯前端 + CDN | 可跑在 Shopify 等托管平台 |

---

## 可迁移的 10 条原则

1. **约束先行**：先定 4 个不可妥协的数字（包体、帧率、设备、周期），再定玩法。
2. **风格 = 性能策略**：toon/平涂/硬阴影/低模不是“便宜”，是“一致”。
3. **一个 shader 画世界**：uber shader + 程序化 + triplanar，减少材质/draw call/贴图。
4. **能合并就合并**：静态关卡合并；角色模块合并；billboard 共享 shader。
5. **不要默认 LOD/烘焙/RT**：先问“这个场景真的需要吗？”
6. **手感靠辅助**：轨迹预测、落地辅助、自动技巧，让玩家看起来强。
7. **领域专家 > 参数瞎调**：找真正懂这项运动/动作的人。
8. **性能是流水线**：真机矩阵 + baseline + CI + agent 循环。
9. **联机从 presence 开始**：位置/旗帜/幽灵，不做权威物理。
10. **技术复盘也是产品**：线程/视频/文档，建立品牌和团队影响力。

---

## 不要照抄的 5 件事

1. **WebGPU-only**：先看受众/浏览器份额；准备 WebGL 降级。
2. **自研 VSM**：只有阴影是风格核心 + 有图形工程能力时才做；否则烘焙/CSM。
3. **R3F v10 alpha**：生产项目要评估 API 稳定性；锁版本/留迁移计划。
4. **一个巨大 merged mesh + 无 LOD**：只适合静态、单区域、相机受限的关卡；开放世界别学。
5. **3 个月/20MB**：这是案例团队/项目的结果，不是通用承诺；按自己的团队和内容重算。

---

## 待验证的问题

- 4K 120fps 是在什么桌面 GPU/浏览器上测的？移动端实际帧率/分辨率是多少？
- WebGPU 不支持的浏览器/设备如何降级？是否有 WebGL 路径？
- VSM 在移动端的 1ms 是在什么分辨率/瓦片配置下测的？有没有 artifacts？
- WebTransport relay 的发送率、插值/外推、容灾怎么做？
- 300+ 关卡版本的管线具体用什么工具链？Blender 插件导出格式？
- 自动技巧的评分/动画选择逻辑？是否有玩家输入影响？
- 18.4MB 是压缩前还是压缩后？Brotli/gzip 后多少？
- 移动端滑动/按钮的具体交互布局和教学？

> 这些问题适合在后续 deep dive/技术分享中继续追。

---

## 来源

- 主线线程：[2128134410180448618](https://x.com/pushmatrix/status/2128134410180448618)
- 资产分布回复：[2128258280438833576](https://x.com/pushmatrix/status/2128258280438833576)
- 游戏：[bfcm.shop/skate](https://bfcm.shop/skate)
- 作者主页：[x.com/pushmatrix](https://x.com/pushmatrix)
