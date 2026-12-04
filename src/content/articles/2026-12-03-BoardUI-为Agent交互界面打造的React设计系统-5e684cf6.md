---
title: "BoardUI：一套为 Agent 交互界面打造的 React 设计系统，源码直接进项目"
created: "2026-12-03"
tags: ["KnowledgeBase","BoardUI","React","前端","设计系统","Agent","开源"]
category: "开发工具"
published: true
---

# BoardUI：一套为 Agent 交互界面打造的 React 设计系统，源码直接进项目

做一个 AI 产品，最容易失控的不是模型，是界面。功能跑通了，聊天框是自己随手拼的，旁边那个展示任务进度的页面又是另一个风格，后台的表格、卡片、表单和前面的 AI 界面像是两个团队做的。想用现成的 UI 组件库收一收，翻一圈才发现大多数库只覆盖普通网页：**"思考中"的指示器、agent 一步步执行的日志、输入框旁边的权限与模型菜单、上下文的用量条**——这些 agent 产品天天要用的部件，主流库里基本没有。

换组件库来回折腾之前，先看看 BoardUI 的解法。

## 它是什么

BoardUI 是一套专门给 **agent 交互界面（agentic interfaces)** 做的 React 设计系统。它的核心主张是：AI 产品需要的部件，和普通后台需要的表格、卡片、表单，应该放在**同一套视觉语言**里，而不是各抄各的。为此它把两边都做了：聊天、思考指示、agent 日志、输入框(composer)、边栏这一整套 agent 专属件，和仪表盘、数据表、设置页这些常规后台件，收进同一批组件里。

仓库本身（GitHub 上目前约 1.4k star，TypeScript），就是这套系统的**免费全量层**——注意这个设计很特别：它不是"把依赖装进 node_modules"，而是用 `npx boardui add` **把组件源码直接复制进你的项目**，你想改哪行改哪行，改完就是你的代码。文件进项目、而不是被包管理工具管着，这是它跟常规组件库最大的区别。

技术底子：TypeScript，用 React Aria Components 保证可访问性，表层是 Tailwind CSS v4，不引入运行时 CSS，深色浅色用同一套 class 切换，配 400+ 个语义 token。

## 它把 agent 界面分成了哪些件

仓库里的免费项约 90 个，分成几层：

**Agent 专属件（这套系统的重头）。** 一个 `agent-chat` 是完整可跑的聊天应用：侧边栏、流式回复、思考指示器、带停止键的输入框、本地多线程的聊天历史栏，没接 key 时还会弹一行配置提示。配套的还有 `agent-thinking`（点波、星形、无穷符号几种"思考中"动画，带计数器和流光标签）、`agent-log`（agent 一步步执行的流式日志）、`composer-loader`（工作时绕输入框转圈的光带）等等。这些是普通 UI 库给不了的。

**后台常规件。** 虚拟化的 `data-grid`（可编辑单元格、范围选取、撤销重做、CSV 导出）、TanStack 的 `data-table`（排序、选择、分页）、`auth-card` 登录注册、通知中心、健康数据卡片这一挂，覆盖到常规后台。

**地基件。** 400+ 语义 token、字号体系、全局样式、工具类，以及给 agent 用的规则文件。

整套仓库还自带一个可运行的示例 app：`/` 是一个聊天页、加一个带两张免费图表的仪表盘、还有登录注册页，全部用仓库里的组件拼成。聊天历史存在访问者浏览器本地，不接数据库。

## 怎么让它跑起来：自带 key，一个变量

拿来跑最快的路径，就是把这个仓库当作一个"自带 key 的 AI 聊天 starter"。部署后只需要填一个环境变量 `AI_API_KEY`，**provider 会从 key 的形状自动识别**，不需要你手动选是 OpenAI 还是 Anthropic：

| key 长这样 | 提供商 | 默认模型 |
| --- | --- | --- |
| `sk-ant-...` | Anthropic | claude-haiku-4-5 |
| `sk-or-...` | OpenRouter | openai/gpt-5-nano |
| `sk-...` | OpenAI | gpt-5.4-mini |
| `AIza...` | Google Gemini | gemini-2.5-flash |
| `vck_...` | Vercel AI Gateway | openai/gpt-5-nano |
| `gsk_...` | Groq | llama-3.3-70b-versatile |
| `xai-...` | xAI | grok-4-fast-non-reasoning |

想换个模型就设 `CHAT_MODEL`。Mistral 和 DeepSeek 的 key 没有可识别的形状，需要额外设 `AI_PROVIDER=mistral` 或 `AI_PROVIDER=deepseek`；要是接 Ollama、LM Studio、vLLM 这类 OpenAI 兼容服务，就设 `AI_BASE_URL` 和 `CHAT_MODEL`。

部署走 Vercel 一键：点仓库里的 Deploy 按钮，粘贴一次 key，第一次部署就能直接对话。本地跑也简单：`npm install`、复制 `.env.example`、填 key、`npm run dev`。

## 装进现有项目：给 agent 一块"照着抄的样板"

如果你已经在做 Next.js 项目，不想动用整个 starter，组件也能单个装进来：

```bash
npx boardui@latest list              # 列全部组件
npx boardui@latest add data-table    # 装一个组件及其依赖
npx boardui@latest add --all         # 全部免费件一次装进来
```

它在装的同时，会把组件源码、以及相关的 token 和字号规则一起拷进项目，不会只丢一个引用进去。而且它是 **agent-native** 的：仓库自带一个 MCP server，Claude Code、Cursor 这类支持 MCP 的 agent 可以直接连上去，让它自己浏览目录、帮你挑组件装进项目——`claude mcp add boardui -- npx -y boardui@latest mcp` 一次配置，然后你只要说"给仪表盘加个数据表和状态卡片"，agent 就会照这套系统的 token 和规则来装，而不是自己手写几个仿冒品。想用 skill 的方式也可以：`npx skills add BoardUI/boardui`。

## 成本和边界，先说清楚

这套东西用起来的爽，来自"自带 key + 部署即聊"，但代价也写得很直白：**请求是记在持 key 的人账上的，而你一旦把 URL 发出去，任何拿到地址的人都能触发请求。** 官网 README 给了三道兜底的闸，从简单到复杂：创建 key 时设一个额度上限；个人部署打开 Vercel 的部署保护；在 `/api/chat` 接口前面放一个限流。key 本身只在服务端读、不会到浏览器，但聊天对访问者是开放的，所以那条额度上限基本是必须的，不是你上线前的可选项。想接本地模型、完全控制成本，用上面说的 `AI_BASE_URL` 指到 Ollama 这类服务即可。

还有两个要如实说的点。一是这个仓库是从 BoardUI 的源码生成的，**不收 pull request**——它相当于"官方对外分发免费源码的窗口"，不是常规大家一起维护的开源社区项目，提需求得走它自己的渠道。二是免费层之外有付费的 **Pro**（一次性买断，非订阅），补充约 30 个更复杂的组件和完整页模板，比如多 Agent 对话、可拖拽的看板、Sankey/雷达等进阶图表、展示 agent 联网调研痕迹的 `web-search`，装法和免费件一样，只是先跑一次 `npx boardui@latest login <key>`。

## 适合谁、不适合谁

这套系统对谁最对味：正在做 **Agent 产品**、人又在 Next.js + Tailwind 这条链上的人。它一次性把"agent 专属部件"这一块空白补上了，而且是能改透的源码。纯做普通后台（一点 AI 成分都没有）的用户，它和一大堆成熟的 datatable/仪表盘方案比，不算特别，不必硬换。指望"拿来一点不改就上线"的，也会因为要自己接 key、配应用结构而觉得烦——它给的是样板和一致的设计语言，不是一件打包好的成品。

如果正被"聊天一个风格、后台又一个风格"困扰，可以先去仓库看一眼那个自带聊天页的示例 app：它一边展示 agent 专属件（思考指示、流式日志、带停止的输入框），一边摆着常规的数据表和仪表盘，同一个视觉系统下的样子，比看组件清单直观得多。觉得对路，再决定是整套 starter 起步，还是挑几个组件装进现有项目。

https://github.com/BoardUI/boardui

`#BoardUI` `#React` `#前端` `#设计系统` `#Agent` `#开源`