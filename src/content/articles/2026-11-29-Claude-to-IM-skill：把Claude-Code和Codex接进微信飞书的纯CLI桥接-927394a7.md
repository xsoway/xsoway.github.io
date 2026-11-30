---
title: "把 Claude Code 和 Codex 接进微信与飞书：Claude-to-IM-skill 的轻量桥接方案"
created: "2026-11-29"
tags: ["- KnowledgeBase"]
category: "- Alan の分享"
published: true
---

# 把 Claude Code 和 Codex 接进微信与飞书：Claude-to-IM-skill 的轻量桥接方案

终端里跑着一个耗时十几分钟的编码任务，人离开工位去开会或吃饭，回来才发现 Agent 早就卡在某条文件写入的权限确认上。要随时在手机上给它发消息、批一次权限，通常得装一整套带图形界面的桌面客户端，或者自己搭一个带公网入口的 Webhook 服务。

[Claude-to-IM-skill](https://github.com/op7418/Claude-to-IM-skill) 走了更轻的一条路：不装桌面端，也不暴露公网端口，只靠一个 Skill 拉起本机 Node.js 后台守护进程，把 Claude Code 或 Codex 接到 Telegram、Discord、飞书/Lark、QQ 和微信五个聊天平台里。

仓库由 [歸藏 (op7418)](https://github.com/op7418) 维护，当前 2.9k star、313 fork、46 次提交、58 个 issue、39 个 PR，MIT 许可。仓库说明写得很直接：它是从同作者的桌面应用 [CodePilot](https://github.com/op7418/CodePilot)（Electron + Next.js 客户端，6.5k star）里把 IM 桥接模块抽出来的，面向偏好纯 CLI、不想常驻完整图形界面的用户。以下内容全部来自仓库公开文档与模块说明，未在本机实跑各平台机器人，线上稳定性与平台风控需要按实际环境自测。

## 仓库里有什么

整个项目围绕“本机守护进程 + 双运行时适配 + JSON 持久化”搭起来，目录和核心文件分工明确：

| 层级 | 文件路径 | 职责 |
|---|---|---|
| Skill 入口 | `SKILL.md` | 定义 Claude Code 斜杠命令与 Codex 自然语言触发规则 |
| 进程与诊断 | `scripts/daemon.sh`、`scripts/doctor.sh` | 管理 `start/stop/status/logs`、清理残留 PID，以及环境与 Token 实时检查 |
| 守护进程与配置 | `src/main.ts`、`src/config.ts` | 组装依赖注入启动桥接；读写 `config.env` 并映射配置 |
| 运行时适配 | `src/llm-provider.ts`、`src/codex-provider.ts`、`src/sse-utils.ts` | 分别把 Claude Agent SDK 的 `query()` 和 Codex SDK 的 `runStreamed()` 转成统一 SSE 流 |
| 权限与存储 | `src/permission-gateway.ts`、`src/store.ts`、`src/logger.ts` | 异步桥接 `canUseTool` 审批；30 个方法的 JSON 写穿缓存存储；正则脱敏与日志轮转 |

用户数据与运行态全落在 `~/.claude-to-im/` 目录下，和 Skill 代码目录分离：

```text
~/.claude-to-im/
├── config.env          # 凭据与配置（chmod 600）
├── data/               # 持久化 JSON 存储
│   ├── sessions.json
│   ├── bindings.json
│   ├── permissions.json
│   └── messages/       # 按会话分文件的消息历史
├── logs/
│   └── bridge.log      # 自动轮转，正则脱敏 Token
└── runtime/
    ├── bridge.pid      # 守护进程 PID
    └── status.json     # 当前状态
```

这种分法有一个直接好处：更新 Skill 代码（无论是 `npx skills add` 还是 `git pull`）时，凭据、会话绑定和历史记录都留在用户目录里，不会跟着重装丢掉。

## 权限审批是怎么跨进聊天窗口的

把编程 Agent 接到聊天软件，最怕两件事：要么为了省事把工具执行权限全放开，要么一遇到改文件、跑命令就卡死。

这个项目把 SDK 的权限回调做成了一条异步阻塞流程，核心在 `src/permission-gateway.ts`：

```mermaid
flowchart TD
    A[Agent 请求调用工具] --> B[SDK 触发 canUseTool]
    B --> C[Provider 发出 permission_request SSE]
    C --> D[Bridge 推送按钮或文本审批到 IM]
    D --> E{5 分钟内收到回复?}
    E -- 允许 --> F[解除阻塞并执行工具]
    F --> G[结果流式回传到 IM]
    E -- 拒绝或超时 --> H[自动拒绝工具调用]
```

流程卡死了两条底线：

1. **工具调用默认走显式审批**。`canUseTool()` 会一直阻塞等待，不会在后台静默落盘。
2. **默认 5 分钟超时自动拒绝**。人在外面没看见消息，不会无限期挂着权限口子，超时后自动按拒绝处理。

同时，守护进程只作为本地进程向外连各平台 API 或长连接，**没有入站网络监听端口**。凭据文件 `config.env` 用 `chmod 600` 锁权限，日志文件通过正则匹配自动把 Token 脱敏，再配合允许用户/频道/服务器白名单限制谁能跟机器人对话。这套默认配置把“本机代码库暴露到公网”的风险收窄到了白名单与单次审批两道门里。

## 五个平台不是同一套体验

文档把五个 IM 平台的能力差异写得很坦白，接入前先看清，省得配完才发现和预期对不上：

| 平台 | 权限确认方式 | 流式预览 | 接入与使用限制 |
|---|---|---|---|
| Telegram | 内联 `[允许] [拒绝]` 按钮 | 支持 | 通过 `@BotFather` 拿 Token；群用需关闭隐私模式；用 `@userinfobot` 查 User ID |
| Discord | 内联 `[允许] [拒绝]` 按钮 | 支持 | 开发者门户建应用，必须开启 `Message Content Intent` 并生成 bot 邀请链接 |
| 飞书 / Lark | 文本 `/perm` 或快捷 `1/2/3` 回复 | 不支持 | 自建应用配长连接与 `im.message.receive_v1`，**必须建版本并审核发布后才生效** |
| QQ | 文本 `/perm ...` 命令 | 不支持 | 仅支持 C2C 私聊（沙箱接入），无群聊/频道；仅图片入站，无图片回复；白名单填 `user_openid` 而非 QQ 号 |
| 微信 / Weixin | 文本 `/perm ...` 或快捷 `1/2/3` 回复 | 不支持 | 本地扫码登录，单账号模式；`CTI_WEIXIN_MEDIA_ENABLED` 仅控入站媒体下载；语音只吃微信自带转文字 `voice_item.text` |

微信那一条细节很能看出作者的取舍：如果微信没有提供 `voice_item.text`，桥接器直接返回错误，不会自己把原始语音下下来再接第三方转写。少一层额外依赖，出问题也好查。

另一个容易踩空的点在 QQ：`CTI_QQ_ALLOWED_USERS` 要填 `user_openid`，填普通 QQ 号不会生效；所接的模型如果不支持图片输入，还要显式把 `CTI_QQ_IMAGE_ENABLED=false` 关掉。

## 装起来要走的几步

前置条件三条：Node.js >= 20；跑 Claude Code 时需要已安装并完成认证的 `claude` CLI（`CTI_RUNTIME=claude` 或 `auto`）；跑 Codex 时需要全局安装 `@openai/codex` 并完成 `codex auth login` 或配置 `OPENAI_API_KEY`（`CTI_RUNTIME=codex` 或 `auto`）。

**Claude Code 安装：**

```bash
npx skills add op7418/Claude-to-IM-skill
```

装完新开会话，直接发 `/claude-to-im setup`（只想接微信也可以直接说 `帮我接微信`）。向导会一步步收集 Token、设置默认工作目录/模型/模式，并立刻调平台 API 校验 Token 是否有效。随后发 `/claude-to-im start` 拉起后台守护进程，关掉终端依然在跑。

**Codex 安装：**

```bash
git clone https://github.com/op7418/Claude-to-IM-skill.git ~/code/Claude-to-IM-skill
bash ~/code/Claude-to-IM-skill/scripts/install-codex.sh
```

脚本会把 Skill 装进 `~/.codex/skills/claude-to-im`，并自动装依赖和构建 daemon（想保留开发软链可加 `--link`）。之后在 Codex 会话里直接用自然语言触发：

| Claude Code 命令 | Codex 自然语言 | 作用 |
|---|---|---|
| `/claude-to-im setup` | `claude-to-im setup` / `配置` | 交互式配置向导 |
| `/claude-to-im start` | `start bridge` / `启动桥接` | 启动后台守护进程 |
| `/claude-to-im stop` | `stop bridge` / `停止桥接` | 停止守护进程 |
| `/claude-to-im status` | `bridge status` / `状态` | 查看运行状态 |
| `/claude-to-im logs [200]` | `查看日志` / `logs 200` | 查看最近 50 或 200 行日志 |
| `/claude-to-im reconfigure` | `reconfigure` / `修改配置` | 交互式修改配置 |
| `/claude-to-im doctor` | `doctor` / `诊断` | 检查环境、配置权限、Token 有效性、PID 与近期报错 |

如果接微信，需要单独在已安装的 Skill 目录下跑一次本地扫码工具：

```bash
# Claude Code 默认安装目录
cd ~/.claude/skills/claude-to-im && npm run weixin:login

# Codex 默认安装目录
cd ~/.codex/skills/claude-to-im && npm run weixin:login
```

命令会生成 `~/.claude-to-im/runtime/weixin-login.html` 并尝试用浏览器打开，微信扫码确认后账号写入 `~/.claude-to-im/data/weixin-accounts.json`；再次运行会替换已绑定账号。

## 什么情况下适合用，什么情况下先别接

先看适用面。已经在日常用 Claude Code 或 Codex CLI、机器常开、只想在手机或公司飞书/微信里顺手发几条指令、盯进度、批权限的人，这套 Skill 比再装一个桌面客户端轻得多，也省去了给自建机器人配域名和反向代理的麻烦。

再看使用条件和限制：

- **依赖本机在线**。守护进程跑在你的开发机上，电脑休眠、断网或关机，IM 里的机器人就失联。需要 7×24 小时在线，得放到常驻主机或云服务器上。
- **飞书审核与微信登录态是两个变量**。飞书企业自建应用需要管理员审批发布版本；微信走单账号扫码登录，且仓库没有承诺长期免重新登录，重度依赖微信渠道前建议先小范围试跑几天，看掉线重连和会话恢复表现。
- **白名单别留空就接生产仓库**。文档支持配置允许用户/频道/服务器列表；一旦机器人能读写本地代码库，先在一个测试目录里把白名单、`doctor` 校验和 5 分钟权限超时走一遍，确认非白名单账号发消息会被拦住，再把工作目录切到正式项目。
- **想要图形化会话管理、文件树预览和桌面权限面板，直接用 [CodePilot](https://github.com/op7418/CodePilot)**。两套方案出自同一作者，一个重桌面全功能，一个只留 CLI 桥接。

跑通验证的最小动作很简单：配好一个渠道，先跑 `/claude-to-im doctor`（或 Codex 里说 `doctor`）确认 Node 版本、配置文件 `600` 权限和 Token 实时校验全绿，再在聊天窗口里让它执行一次需要审批的测试文件修改，核对“收到审批提示 → 点击允许或回复快捷指令 → 返回结果 → 故意不回复等 5 分钟自动拒绝”整条流程是否按预期工作。跑稳以后，再接入日常仓库。

参考来源：

- 仓库首页与英文说明：https://github.com/op7418/Claude-to-IM-skill
- 中文说明文档（安装、五平台指南、组件与安全说明）：https://github.com/op7418/Claude-to-IM-skill/blob/main/README_CN.md
- 同作者桌面端项目 CodePilot：https://github.com/op7418/CodePilot
- 作者 GitHub 主页：https://github.com/op7418

#ClaudeCode #Codex #ClaudeToIM #IM桥接 #AI编程 #AgentSkill #开源项目
