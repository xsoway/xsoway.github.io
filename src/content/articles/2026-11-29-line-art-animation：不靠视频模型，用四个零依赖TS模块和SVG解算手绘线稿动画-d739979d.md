---
title: "不靠视频模型，用四个零依赖 TS 模块画出会走路的线稿动画：line-art-animation 解读"
created: "2026-11-29"
tags: ["- KnowledgeBase"]
category: "- Alan の分享"
published: true
---

# 不靠视频模型，用四个零依赖 TS 模块画出会走路的线稿动画：line-art-animation 解读

想给网页、文档或产品介绍加一段手绘线稿动画，通常会遇到两难：用 AI 视频模型生成，画幅一放大就糊、角色走路容易飘、更没法响应鼠标点击；手写 SVG 关键帧，又得一点点调关节角度和昼夜配色，工作量不小。

[line-art-animation](https://github.com/JDhruv14/line-art-animation) 走了另一条路线：它把纸上墨线风格的交互动画封装成一个多客户端 Agent 插件（Skill + 本地 MCP 服务）和一套极小的零依赖 TypeScript 库。所有画面在浏览器里用 SVG 实时绘制，任意缩放不失真，人物能走、能跑、能响应点击和鼠标风力，整个场景还能从白天过渡到夜晚。

项目由 Dhruv Jaradi（`JDhruv14`）开源，当前 1.4k star、194 fork、7 次提交、1 个 issue、3 个 PR，MIT 许可，代码构成 94.8% 为 TypeScript（外加 3.3% HTML 与 1.9% Shell）。以下信息全部来自仓库公开说明与示例代码，未在本机实际运行预览和 FFmpeg 导出，实际渲染帧率与长场景性能需按本机环境验证。

## 仓库里有什么

整个仓库把“给 Agent 看的规范”、“给浏览器跑的零依赖库”和“录视频/量参考片的脚本”分得很清楚：

| 目录或文件 | 职责 |
|---|---|
| `skills/line-art-animation/`、`SKILL.md`、`references/` | Agent 技能说明与参考指南，涵盖风格规则、运动、场景、校验、参考视频对齐与视频渲染 |
| `lib/` | 4 个零依赖 TypeScript 核心模块：`ink.ts`（墨线绘制原语）、`gait.ts`（步态解算器）、`motion.ts`（弹簧、单摆与风力）、`daynight.ts`（昼夜调色板） |
| `examples/walker/` | 约 150 行的单人示例：提公文包、戴红围巾的男子走过卡片，点击后会脱帽致意 |
| `examples/village/` | 完整互动场景：运河边的町屋街区、茶馆、澡堂、按作息移动的村民、猫、鸟、船夫、亮灯窗户与倒影，约十余处交互 |
| `scripts/` | 确定性逐帧录屏脚本 `capture.ts`，以及测量参考视频步态的 `clip.ts`、`frames.sh` |
| `mcp/server.mjs` | 本地 stdio MCP 服务，暴露 `list_kit_files` 和 `read_kit_file` 供 Agent 按需读规范、库与示例 |

仓库根目录还同时放了 `.claude-plugin`、`.codex-plugin`、`.cursor-plugin`、`.agents/plugins`、`gemini-extension.json` 与 `plugin.json`，一套代码直接适配六种主流编码客户端。

## 它把“像手绘、不飘步”做成了数学规则

仓库最有辨识度的设计不在提示词长度，而在 `lib/` 里这四个零依赖模块怎么把美术感觉翻译成几何约束：

**1. 双开放墨线画肢体（`lib/ink.ts`）。**
每个角色在独立坐标系里绘制，身高约 95 单位，双脚落在 `y = 120`，再通过变换放进场景。四肢不是一根单线条，而是围绕关节曲线画出的两条开放钢笔笔触，再配合 SVG 滤镜（`inkDefs`），让矢量图形显出手绘墨水质感。

**2. 步态靠解算，不靠硬凑关键帧（`lib/gait.ts`）。**
README 直接给出了一段完整可运行的双腿行走代码：

```ts
import { el, limb, shoe, place, inkDefs, run } from './lib/ink.ts';
import { gait } from './lib/gait.ts';

const walk = gait({ kind: 'walk' });
let phase = 0, x = 60;
run((t, dt) => {
  phase += dt / walk.period;
  x += walk.speed * 1.25 * dt; // 按步态速度移动，脚底不会打滑
  place(fig, x % 520 - 20, 196, 1, 1.25);
  const p = walk.pose(phase);
  p.feet.forEach((foot, i) => {
    legs[i].draw([p.hip, foot.knee, foot.ankle]);
    shoe(shoes[i], foot.ankle, foot.pitch);
  });
});
```

`gait()` 不是播预设动画，而是实时算出来的：着地脚按精确的前进速度向后退（解决纸片人“滑步”问题），摆动腿走最小急动度轨迹，每一步先抬脚跟再离脚尖，胯部高度由着地腿能撑起的高度决定——单脚支撑时身体自然抬起，双脚落地时自然下沉。衣物再围绕膝盖和脚踝绘制，所以大衣或和服会跟着步幅自然开合。

**3. 昼夜切换只换两层样式（`lib/daynight.ts`）。**
`palette(τ)` 根据一天中的时间（`0` 为午夜，`0.5` 为正午）算出天空、纸面和墨色。所有墨线使用 `currentColor`，纸面填充带 `.pp` 类名，调用 `applyPalette()` 就能把整幅昼景切到深靛蓝夜色下的浅墨线，同时让窗户和灯笼亮起来。

## 从实时网页到 1080p 视频，还能反推参考视频的步态

除了直接嵌进网页，仓库把“录成视频”和“临摹参考片”两件事也做成了脚本：

```mermaid
flowchart LR
    A[本地 Vite 预览页面] --> B[scripts/capture.ts 驱动无头 Chrome]
    B --> C[通过 CDP 每次精确推进 1 帧并截 PNG]
    C --> D[FFmpeg 压制成 H.264 MP4]
    E[参考短视频 clip.mp4] --> F[scripts/clip.ts 测周期与脚部暗斑]
    F --> G[scripts/frames.sh 输出带测量网格的帧图]
    G --> H[对照网格还原步态与叠加校验]
```

两个工程细节很实在：

- **录屏不看机器快慢**：`scripts/capture.ts` 不依赖任何 npm 包，直接通过 Chrome DevTools Protocol 驱动本机 Chrome/Chromium，每截一张图才把场景时间精确推进一帧。即便电脑卡顿，导出的 30fps 视频也不会掉帧或变速，最后交给 FFmpeg 合成 1080p MP4。
- **参考片先按时间重采样**：社交平台下载的视频大多是可变帧率（VFR），`scripts/clip.ts` 和 `frames.sh` 会先测出循环周期、提取每帧暗斑（如脚部位置）并输出带测量网格的帧图，配合 `references/matching.md` 里的叠加比对模式，让 Agent 按真实节奏写步态参数。

## 怎么装、怎么跑

运行前提是客户端 PATH 里有 **Node 22.18 及以上版本**。如果只装 Skill 和本地 MCP 服务，不需要 `npm install`，也不需要账号凭据或联网。

不同客户端的本地安装命令（在克隆后的仓库根目录执行）：

| 客户端 | 本地安装命令 |
|---|---|
| Claude Code | `claude plugin marketplace add "$PWD"` 后执行 `claude plugin install line-art-animation@line-art-animation-kit`（单次试用可用 `claude --plugin-dir "$PWD"`） |
| Codex | `codex plugin marketplace add "$PWD"` 后执行 `codex plugin add line-art-animation@line-art-animation-kit` |
| GitHub Copilot CLI | `copilot plugin marketplace add "$PWD"` 后执行 `copilot plugin install line-art-animation@line-art-animation-kit` |
| Gemini CLI | `gemini extensions install "$PWD"` 后重启 |
| VS Code | 执行 `Chat: Install Plugin from Source` 选择仓库目录 |
| Cursor | 用 `git archive` 排除根目录 `plugin.json` 与 `mcp.json` 后解压到 `~/.cursor/plugins/local/line-art-animation` |

不支持插件安装的客户端，可以直接把仓库放进对应 skills 目录（如 `~/.claude/skills/line-art-animation`），并在 MCP 配置里用 `node` 启动 `mcp/server.mjs` 的绝对地址。本地 MCP 服务可用 `node --test mcp/server.test.mjs` 做自检。

想先看两个内置示例的效果，在仓库里装依赖启动 Vite：

```bash
npm install
npm run dev   # 打开 http://localhost:5173
```

在 `village` 示例里，可以拖太阳/月亮改时间、晃鼠标起风，或者点村民、窗户、灯笼、风铃、猫、鸟和水面触发交互；也支持 URL 参数控制调试，比如 `?start=0.9` 指定起始时间、`?tau=0.5` 锁定正午、`?day=30` 让一整天压缩到 30 秒、`?debug` 手动单步推进。

## 适用场景与前提限制

适合给技术博客、文档站、产品着陆页或独立项目做轻量、可交互、低体积的装饰性线稿场景，也适合需要精准控制循环周期和 1080p 矢量级清晰度的科普/片头短片。

接入前有四条前提要看清：

- **Node 版本门槛高**：明确要求 Node 22.18 或更新版本，老环境直接装插件会卡住。
- **附加能力依赖外部工具**：单用 Skill 和 MCP 无需装包，但跑本地示例需要 `npm install`，逐帧录屏需要本机 Chrome/Chromium（或设置 `$CHROME`），视频压制和参考片分析需要 FFmpeg。
- **风格固定在纸上墨线**：它的优势正是把单色墨线、开放笔触、步态解算和昼夜双色板拧紧了；如果需要写实人物、3D 镜头或复杂色彩渐变，它不在能力范围内。
- **先跑自检再生成复杂场景**：安装后建议先跑 `node --test mcp/server.test.mjs` 验证 MCP 服务，再跑 `npm run dev` 打开 `walker` 和 `village` 确认交互与渲染正常，接着让 Agent 做一个单人小场景（比如“黎明面包店里端托盘的面包师”）跑一遍 `npm run typecheck`，确认无报错后再扩展到多角色场景或视频导出。

参考来源：

- 仓库主页与完整说明（模块清单、步态代码、多客户端安装、录屏与参考片脚本）：https://github.com/JDhruv14/line-art-animation

#SVG动画 #TypeScript #ClaudeCode #Codex #MCP #AgentSkill #前端动效 #开源项目
