# Browser 3D Game Skill

一个面向 [OpenCode](https://opencode.ai) 的技能：用 **three.js / R3F + WebGPU + Rapier + 程序化 toon 美术** 制作高性能浏览器 3D 游戏。

内容提炼自 Shopify 2026 BFCM 滑板游戏作者 Daniel Beauchamp（[@pushmatrix](https://x.com/pushmatrix)）的 17 条技术线程与 15 条作者回复，并整理成可执行的生产流程、技术模式、预算表和验收清单。

> 这是一个独立的社区整理项目，与 Shopify 官方无关。案例中的帧率、包体、耗时均为作者公开自述的数据，不是通用保证。

## 安装

把仓库放到 OpenCode 的全局 skills 目录，文件夹名使用 `browser-3d-game`：

### macOS / Linux

```bash
git clone https://github.com/<your-username>/browser-3d-game-skill.git ~/.config/opencode/skills/browser-3d-game
```

### Windows（PowerShell）

```powershell
git clone https://github.com/<your-username>/browser-3d-game-skill.git "$env:USERPROFILE\.config\opencode\skills\browser-3d-game"
```

也可以手动复制 `SKILL.md` 和 `references/` 到：

```
~/.config/opencode/skills/browser-3d-game/
```

## 使用

在 OpenCode 中直接描述任务即可触发，例如：

- “用 browser-3d-game 做一个网页 3D 滑板游戏”
- “网页 3D 游戏怎么把 draw call 压下来？”
- “帮我评审这个 WebGPU 游戏的技术方案”
- “拆解 Shopify BFCM skate 案例”

技能会按以下主线工作：**约束 → 范围 → 技术栈 → 手感原型 → 美术/材质 → 关卡 → 内容/联机 → 性能基准 → 资产预算 → 发布 → 验收**。

## 仓库结构

```
.
├── SKILL.md
├── references/
│   └── bfcm-skate-2026-case-study.md
└── README.md
```

- `SKILL.md`：主技能文件，包含生产流程、代码模式、预算表、检查清单和交付物模板。
- `references/bfcm-skate-2026-case-study.md`：原线程逐条拆解、15 条作者回复、18.4MB 资产分布表、可迁移原则与“不要照抄”的部分。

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

## 安全说明

本仓库只包含技能文档和公开案例的整理内容：

- 不包含任何 API key、访问令牌、密码、私钥或账号凭据。
- 不包含任何 `.env`、本地配置或浏览器数据。
- 所有外部链接均指向公开来源。

如果你要提交改动，请确保不要把自己的密钥或个人信息带进仓库。

## 来源

- 作者线程：https://x.com/pushmatrix/status/2128134410180448618
- 资产分布回复：https://x.com/pushmatrix/status/2128258280438833576
- 游戏：https://bfcm.shop/skate
- 作者主页：https://x.com/pushmatrix

## License

未指定。你可以根据自己的需要添加许可证。
