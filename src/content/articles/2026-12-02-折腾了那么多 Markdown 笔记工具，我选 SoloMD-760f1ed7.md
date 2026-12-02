---
title: "折腾了那么多 Markdown 笔记工具，我选 SoloMD"
created: "2026-12-02"
tags: ["KnowledgeBase","SoloMD","Markdown","知识管理","AICoding","软件测试"]
category: "Alan の自用开源"
published: true
---

# 折腾了那么多 Markdown 笔记工具，我选 SoloMD

Markdown 笔记工具折腾了一圈，SoloMD 是目前最合我用的一个。对我来说，它接近一个完美的日常笔记工具。

说“完美”有点满，不过我挑工具的要求其实挺具体。公众号文章已经按日期放在文件夹里，稿件顶部有标题、摘要和标签。测试笔记也一样，会留环境、复现步骤和相关资料。有时得给别人一份 PDF，有时想让 Codex 回查旧记录。打开同一个目录，能写、能找、能交出去，这几件事我希望少换几次工具。

SoloMD 的起点就是一个本地文件夹。打开目录，现有的 `.md` 文件就能接着写。需要顺着一篇笔记找另一篇时，有双链和反链。文章写完，可以直接导出。想让外部 AI 按笔记关系查资料，还有 MCP，可以把查找、读取和反链查询交给 AI 客户端。单独看，每样都有别的工具能做。把它们放到同一份 Markdown 目录里，才是我选它的理由。

## 写作时看正文，检查时看源码

写公众号文章，读到半句时注意力应该还在那半句上。SoloMD 有三种编辑方式。纯所见即所得会隐藏 Markdown 标记，光标移到那一行也一样。实时预览只在当前行露出标记，适合边写边改。源码和分屏模式则适合检查 YAML、代码围栏和图片路径。比如一篇稿子刚交给 Agent 批量改过，切回源码，就能看清它有没有动文章头的字段。 [SoloMD 中文文档](https://github.com/zhitongblog/solomd/blob/v5.4.8/README.zh.md)

项目采用 Tauri 2 和 Rust 处理桌面应用及本地操作，编辑界面用 Vue 3 和 CodeMirror 6。源码里，读写文件、搜索目录、查询反链和修改 Frontmatter 属性各有对应入口，MCP 则是单独的程序。日常写稿走应用界面，外部 Agent 可以通过 MCP 接口查同一个目录。只让 Codex 帮忙读几篇文章时，给出路径就行。涉及一批笔记的搜索和反链查询，MCP 才能派上用场。 [桌面应用入口](https://github.com/zhitongblog/solomd/blob/v5.4.8/app/src-tauri/src/lib.rs) · [编辑器依赖](https://github.com/zhitongblog/solomd/blob/v5.4.8/app/package.json)

成稿要交给别人时，SoloMD 的导出面板支持 PDF、Word、HTML 和 EPUB 等九种格式。这里真正省一步的是，可以从原稿直接做交付副本。比如同一份测试说明，工程师继续用 Markdown 改，参与评审的人看 PDF。带 Mermaid、中文字体或者宽表格的稿件，交付前仍要打开目标文件检查一遍。 [SoloMD 导出说明](https://github.com/zhitongblog/solomd/blob/v5.4.8/README.zh.md#使用)

## Typora、MarkText、Obsidian 和 Notion 各有接得住的活

轻和重得看手上的活。只改一篇文章，笔记之间几乎没关系，编辑器越干净越容易专注。要在几年积累的资料里回查结论，反链就很实在。若是团队要分派负责人、维护状态和复用视图，数据库的工作量也有理由。

| 工具 | 我会把哪类事交给它 |
| --- | --- |
| Typora | 专心写一篇文章、说明书或文档。写和预览在同一个界面，也能通过文件树浏览目录。 |
| MarkText | 想找开源的桌面 Markdown 编辑器，日常写单篇文件和实时预览。 |
| SoloMD | 同一批本地稿件需要日常编辑、跨笔记查找、导出，有时还会接给 Agent 读。 |
| Obsidian | 已经建起相互关联的个人知识库，想用双链、反链、图谱和社区插件扩展。默认功能也能从普通 Markdown 文件夹开始。 |
| Notion | 多人共用项目页，需要数据库属性、状态、不同视图和协作。导出时，普通页面可用 Markdown，数据库可用 CSV。 |

Typora 和 MarkText 是这里的轻量参照，指的是单篇写作的使用方式。Obsidian 的插件可以把一堆笔记做成专题索引，也可以加上适合个人习惯的录入方式。只用内置功能时，打开目录照样能写。Notion 的能力更偏团队工作区，一份稿子如果需要同时挂进项目、记录负责人、安排进度，那些数据库属性自然有用。这里没有做启动速度或内存对比。 [Typora](https://typora.io/) · [MarkText](https://github.com/marktext/marktext) · [Obsidian](https://obsidian.md/) · [Notion 数据库](https://www.notion.com/help/intro-to-databases) · [Notion 导出说明](https://www.notion.com/help/export-your-content)

个人笔记更多时候用不上那套项目管理能力。写下来的判断需要能找到出处，图片最好和正文一起带得走。SoloMD 让我倾向于把文件夹继续当成主存档。即使以后换编辑器，仍然拿得到原始 Markdown。双链跳转、附件路径和部分元数据的呈现会随应用变化，换工具时可以拿几篇复杂笔记核对。

## 拿一个测试笔记目录试试

举个模拟例子。手上有一份发版检查清单、一份退款状态记录，还要根据它们写一份回归说明。可以先复制这三篇到一个独立目录，再用 SoloMD 打开。macOS 可从 GitHub Releases 下载通用安装包，v5.4.8 的发布列表标为 31.2 MB。项目也提供 Windows、Linux、iOS/iPadOS 和 Android 的下载渠道。单纯在本机写作和查笔记，本地目录就够了。 [SoloMD v5.4.8 发布页](https://github.com/zhitongblog/solomd/releases/tag/v5.4.8) · [安装包列表](https://github.com/zhitongblog/solomd/releases/expanded_assets/v5.4.8)

```text
release-notes/
├── 发版检查清单.md
├── 退款状态记录.md
└── 退款回归说明.md
```

在《退款回归说明》引用 `退款状态记录`，给这篇说明加上 `tags` 和 `environment`。保存后用另一个编辑器打开原文件，核对 YAML 字段和链接。回到《退款状态记录》，查看反链列表里有没有这篇说明。最后把说明导出为 PDF，检查中文、表格和图片。如果原文件可读、反链能跳转、PDF 也能直接交付，这批笔记就跑通了日常用法。

如果还想用 Agent 根据现有记录整理回归要点，可以把 `solomd-mcp` 的 `--workspace` 指到这个示例目录。v5.4.8 源码里，搜索和读取在默认配置下可用，写入工具需要显式加 `--allow-write`。让 Agent 先列出每条建议引用的文件，再由人回去看原文，尤其要确认它有没有把旧版本状态当成本次验收口径。模板、模型和写作习惯以后都可以调整，原始资料仍在这个目录里。 [MCP 启动参数](https://github.com/zhitongblog/solomd/blob/v5.4.8/mcp-server/src/main.rs#L38-L63) · [MCP 工具实现](https://github.com/zhitongblog/solomd/blob/v5.4.8/mcp-server/src/tools.rs)

SoloMD 的本地优先也有实际成本。跨设备时，可以按工作区选择 WebDAV、云盘或 Git 等同步方式，先确认设备和同步方式匹配。启用 AutoGit 时，工作区会有 Git 快照。已经用 Git 管理文章的人，可以先用副本看自动提交是否符合自己的提交习惯。AI 也要分开看。本地模型需要已有的模型服务，选用云模型时，应用会把 AI 请求发给选定的服务商。 [同步、AutoGit 与 AI 说明](https://github.com/zhitongblog/solomd/blob/v5.4.8/README.zh.md)

折腾笔记工具的时候，我很容易先看它能搭出什么系统。现在我更在意的是，今天要加的一段说明，能不能就在原来的文件里写完。写完以后还能发给别人，隔几周能顺着原文找回来。对我的日常写作和工程记录，SoloMD 把这几件小事放在了一起。

## 来源说明

项目能力以 v5.4.8 的发布资料、中文文档和对应源码为依据。同类产品对照参考各自官方资料。退款回归目录为模拟示例，可用来核对工作区、双链和导出是否符合实际需要。

[SoloMD GitHub 项目及下载入口](https://github.com/zhitongblog/solomd)

**推荐标签** #SoloMD #Markdown #本地笔记 #知识管理 #AI工具 #软件测试
