---
title: "用单文件 HTML 和 Playwright 校验做图：guizang-social-card-skill 怎么把社交卡片变成可控工程"
created: "2026-11-29"
tags: ["- KnowledgeBase"]
category: "- Alan の分享"
published: true
---

# 用单文件 HTML 和 Playwright 校验做图：guizang-social-card-skill 怎么把社交卡片变成可控工程

让生图模型直接画带大段中文的小红书组图或公众号封面，常见结果是字歪、排版漂、同一套文章配出的 21:9 头图和 1:1 分享卡各长各的。反过来用前端框架搭模板，又得维护一整套构建工具。

[guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) 换了一种做法：不让生图模型硬画排版，而是让 Agent 写一份单文件 HTML，再交给本地 Playwright 渲染成 PNG（视频素材则走 Live Photo 打包分支）。它由 [歸藏 (op7418)](https://github.com/op7418) 维护，是同作者 `guizang-ppt-skill` 的姊妹项目——PPT 面向横向翻页演讲，这个仓库专门解决信息流图文与公众号封面对。

仓库当前 8.3k star、626 fork、15 次提交、12 个 issue、3 个 PR，采用 AGPL-3.0 协议（另附 `COMMERCIAL_LICENSING.md` 商业许可说明），语言构成以 HTML（56.9%）和 JavaScript（38.1%）为主，带少量 Swift（3.2%）与 Python（1.8%）。以下内容全部来自仓库公开说明与目录清单，未在本机实跑出图和 Live Photo 导出，实际渲染速度与平台发布表现需按本机环境自测。

## 仓库里有什么

项目不靠前端打包链，把工作流、版式规范、种子模板和校验脚本分成四块：

| 层级 | 目录或文件 | 职责 |
|---|---|---|
| 流程与产品文档 | `SKILL.md`、`PRODUCT.md`、`HANDOFF.md`、`AGENT.md` | 7 步主工作流、产品取舍、版本交接记录与代理约束 |
| 种子模板与素材 | `assets/template-editorial-card.html`、`assets/template-swiss-card.html`、`assets/magazine-bg-webgl.js`、`assets/screenshot-backgrounds/` | 两套视觉的 HTML 种子模板、WebGL 墨流背景、9 张 WebP 真实材质截图底图 |
| 渲染与校验脚本 | `scripts/render.mjs`、`scripts/gz-theme.mjs`、`scripts/gz-fonts.mjs`、`validate-social-deck.mjs` | 字体子集化与 PNG 截图、品牌色收敛、商业字体登记、Playwright 9 条 DOM 校验与 Live Photo 处理 |
| 规则参考库 | `references/` 下 16 份文档 | 平台尺寸、28 个版式骨架、10 套色票、11 个小红书品类路由、文字压图避让与 Live Photo 规范 |

画板尺寸直接按平台写死在 CSS 类里：

- 小红书 3:4 图文：`.poster.xhs`（`1080×1440`）
- 公众号 21:9 头图：`.poster.wide`（`2100×900`）
- 公众号 1:1 分享卡：`.poster.square`（`1080×1080`）

同一篇公众号文章可以一次渲出 21:9 和 1:1 两张图，配色、字体和层级共用同一份 HTML，避免头图和分享卡风格割裂。

## 为什么宁可限制自由，也不让 Agent 自由发挥

这个仓库在设计上有三条很明确的硬约束，目标都是把“偶尔好看”变成“反复稳定”：

**1. 双视觉系统 + 28 个版式骨架，先选后改。**
仓库内置电子杂志风（Editorial，16 个骨架 `M01–M16`，偏故事、旅行、阅读与人物观察，字体用 Playfair Display + Noto Serif）和瑞士国际主义风（Swiss，12 个骨架 `S01–S12`，偏产品测评、数据、清单与工具教程，字体用 Inter + Helvetica）。两套系统共用 7 步工作流，但明确禁止 Agent 自己发明不存在的版式。

**2. 禁止随手写 hex 色值。**
Editorial 提供 6 套预设（墨水经典、靛蓝瓷、森林墨、牛皮纸、沙丘、午夜墨），Swiss 提供 4 套锚点色（克莱因蓝 IKB `#002FA7`、柠檬黄 `#FFD500`、柠檬绿 `#C5E803`、安全橙 `#FF6B35`），切换主题只需改 `<html data-theme="...">`。所有文字、线条和强调色都按 WCAG + APCA 对比度规则算好。如果确实要用品牌主色，必须跑 `node scripts/gz-theme.mjs brand "#FF2442" --family magazine`（瑞士风换 `--family swiss`），脚本会把颜色收进允许的明度与彩度范围，达不到可读性要求就直接拒绝。

**3. 校验靠 Playwright 真测 DOM，但默认不自动跑。**
`validate-social-deck.mjs` 不是正则扫代码，而是用 Playwright 打开真实页面测量 9 项指标：

| 规则 | 检查内容 |
|---|---|
| `R1 Overflow` | 任意 section 超出 `.poster` 画板即报错，并按超出像素给出修正阶梯 |
| `R2 Footer Collision` | 正文压住底部页脚或页码 |
| `R3 Swiss Bold Display` | 瑞士风大标题违反“字号越大字重越细”时报警 |
| `R4 Min Readable Font` | 正文、说明或标签字号低于手机可读下限 |
| `R5 4-Band Density` | 将 1440 高画布切为 4 条横带，检查空带是否缺少主动留白理由 |
| `R6 H-XL Line Cap` | `.h-xl` / `.h-display` / `.h-statement` 行数超过画板预算 |
| `R7 Figure Margin Drift` | 浏览器默认 `<figure>` 外边距导致版式偏移 |
| `R8 Visual Bounds` | 实测可见内容上下边界，报告溢出或底部大块空白 |
| `R9 Title Gap` | 标题与下一块内容间距过窄 |

一个实用的工程细节写在 `SKILL.md` 里：出完 PNG 后先给用户看图，再问要不要跑 validator，默认不自动执行，避免每轮改稿都白等几十秒。

## 7 步工作流与 Live Photo 分支

```mermaid
flowchart LR
    A[1. Intake 收集平台/风格/素材/图片] --> B[2. 选视觉系统与 10 套主题之一]
    B --> C[3. 从 28 个版式骨架选型改文案]
    C --> D[4. 备图与落盘 SOURCES.md]
    D --> E{静态卡片还是视频?}
    E -- 静态卡片 --> F[5a. 单文件 HTML + render.mjs 出 PNG]
    E -- Live Photo --> G[5b. 3s/5s 信息量判断 + 首帧检查 + 打包 JPG/MOV/.pvt]
    F --> H[6. 先看图再按需跑 9 条校验]
    G --> H
    H --> I[7. 按反馈改样式或换版式重渲]
```

有两个细节省掉了不少返工：

- **图源优先级写死**：用户图优先；没图时在 Intake 阶段一次性给三个选项（自己拍图 / 用当前 Agent 接的模型生图 / 网络取图），不再反复劝导。网络取图按 `Unsplash → Pexels → Flickr CC → Wallhaven → 直接搜索` 的顺序抓到本地，并自动生成 `SOURCES.md`。满铺图要先找安静区（quiet-zone）避开人脸和主体，只在必要时加局部 tint，不默认盖全图黑罩。
- **Live Photo 先按静态卡成立**：小红书按 5 秒规划，微信公众号文章内按 3 秒规划，支持单视频、二/三/四宫格、三连拼图以及长视频稀疏抽帧诊断（contact sheet）。它明确不做长视频正片剪辑，而是先确认首帧作为一张静态卡成立，再输出 `JPG + MOV + .pvt`。文档也提前交代了发布限制：桌面端和网页端通常无法直接把 `.pvt` 当作实况图发布，需要把 `.pvt` 传到 iPhone 后从对应 App 发布。

## 怎么装、怎么用

它需要本地文件读写和 Shell 执行能力，适合 Claude Code、Codex、Cursor 或其他本地 Agent，不适合普通网页聊天框。

**安装（Claude Code 推荐一行命令）：**

```bash
npx skills add https://github.com/op7418/guizang-social-card-skill --skill guizang-social-card-skill
```

也可以手动克隆到 `~/.claude/skills/guizang-social-card-skill`，确认 `SKILL.md`、`assets/`、`references/` 三项齐全。首次出图前在 Skill 目录装一次依赖：

```bash
npm install
node scripts/render.mjs path/to/task-dir
```

`render.mjs` 会按页面实际用到的字符把字体子集化打进 HTML（首次运行会把字体缓存到本机），等背景和图标就绪后按原尺寸截成 `output/<id>.png` 并核对像素尺寸。如果本机有已购商业字体，可用 `node scripts/gz-fonts.mjs add ...` 登记，内置进本地 HTML 且不会上传。

装好后直接用自然语言触发，例如：

- `帮我基于这篇文章做一套瑞士风小红书图文，5 张，IKB 蓝。`
- `帮我把这篇文章做成公众号封面对：21:9 头图 + 1:1 分享卡，视觉保持一致。`
- `把这段咖啡视频做成小红书 5 秒 Live Photo，标题只放一组，避开杯子和手。`

## 使用条件与不适合的场景

作者在 `references/category-cookbook.md` 里把 11 个小红书品类按能做的程度分了三档，这比“全品类通用”实在得多：

- **文、结构、图全覆盖**：旅行、职场、推荐（指定子类后）。
- **文与版式覆盖，图靠用户或搜图源**：游戏、影视、美食（食谱方向）、彩妆（教程方向）、健身、家居、穿搭（精选方向）。
- **明确不接**：OOTD 实拍流、梦核、仿胶片调色、真实测肤美妆这类重度依赖摄影与后期的方向，以及横向翻页 PPT（归 `guizang-ppt-skill`）、长视频剪辑和纯修图。

另外有三条硬条件接入前要看清：

- **AGPL-3.0 带网络传染条款**。自己本地用没问题；一旦改了代码并部署成在线 Web/SaaS 服务给他人使用，必须公开完整修改后源码，商业闭源需求要看仓库里的 `COMMERCIAL_LICENSING.md`。
- **AI 生图不在本 Skill 内部**。需要 AI 配图时，依赖你当前 Agent 接入的生图工具或模型。
- **首次验收建议拿一篇现成文章跑小样本**。先出一对公众号 `21:9 + 1:1` 封面或一套 3 张小红书图文，跑一次 `node validate-social-deck.mjs <任务目录>`，确认本机 Playwright、字体缓存、像素尺寸和中文断行都正常，再批量进内容流水线。

参考来源：

- 仓库首页与中文说明（目录、工作流、9 条校验规则、10 套主题、Live Photo 与 AGPL-3.0 说明）：https://github.com/op7418/guizang-social-card-skill
- 作者 GitHub 主页：https://github.com/op7418

#ClaudeCode #Codex #SocialCard #小红书图文 #公众号封面 #Playwright #AgentSkill #开源项目
