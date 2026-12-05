---
title: "重构了几个老项目后，我把 OpenAI Agents SDK + Harness 封装成了一套生产级脚手架"
created: "2026-12-02"
tags: ["- KnowledgeBase"]
category: "- Alan の开源"
published: true
---

# 重构了几个老项目后，我把 OpenAI Agents SDK + Harness 封装成了一套生产级脚手架

最近连续重构和优化了几个老项目，把原本靠硬编码和 `if-else` 串联的业务流程，一步步升级成了 AI 驱动的 Agent 架构。

做完两三个项目后，我发现了一个极其消耗心力的痛点：**每开一个新窗口和 AI 结对编程，我都要把同样的话重新讲一遍**——

- “底层框架统一用 OpenAI Agents Python SDK，不要自己手写 `while True` 裸调接口；”

- “要融入 Harness 外骨骼和 Agent Loop 的思想，把超时、最大步数、护栏和异常兜底收口；”

- “老系统的同步函数别直接乱改，注意别阻塞事件循环，工具报错别把整个循环炸断；”

- “一定要把埋点、结构化日志、`trace_id` 透传做好，后面我们还要做统一的 **Agent 调度监控平台**！”


讲一遍是沟通，讲五遍就是工程债务。架构约束如果只存在于聊天记录里，AI 下一轮就会忘，人一换项目就会漏。

结合我自己的业务特点、重构踩坑经验，以及未来对接调度监控的刚需，我索性把这套方法论彻底代码化和规范化，整理出了一套统一的工程脚手架—— `agent-harness-scaffold`。

这篇文章就来完整拆解这套脚手架的设计思路、核心功能，以及**新项目怎么开箱即用、老项目如何零侵入改造**。

## 一、核心理念：SDK 负责跑 Loop，Harness 负责套“外骨骼”

理解 Agent 运行机制，最直观的方式就是看它的最小执行循环（Agent Loop）：**思考 → 调用工具 → 获得结果 → 再次思考**，直到模型判定任务完成（`end_turn`）跳出循环。

这个极简循环帮我们给 Agent 祛了魅——本质上，**Agent 就是大模型的“外骨骼（Harness）”**。但在真实生产环境中，光有一个 `while True` 远远不够：工具报错怎么办？模型陷入死循环烧光 Token 怎么办？返回几万字日志撑爆上下文怎么办？出了问题怎么定位是第几轮、哪个工具拖慢了响应？

因此，这套脚手架确立了一个核心架构原则：**不重复造轮子，而是「SDK 原生 Loop + 自研 Harness 外骨骼 + 观测性底座」**：

- **Agent Loop（执行引擎）**：交给 OpenAI Agents Python SDK 原生的 `Runner` 驱动，专注多轮推理与工具调度。

- **Harness（控制外骨骼）**：围绕 `Runner` 封装统一调度器，接管熔断、超时、护栏、生命周期钩子与异常兜底。

- **Observability（监控底座）**：从第一天就固化 `trace_id`、结构化 JSON 日志与标准化指标契约，让每次非确定性推理都变得可追踪、可告警、可评测。

```mermaid
flowchart TD
    subgraph Entry["1. 业务接入与上下文透传 (core)"]
        REQ["用户请求<br/>FastAPI / CLI / MQ"] --> CTX["构造 AgentContext<br/>生成 trace_id / run_id<br/>绑定 contextvars"]
        CTX --> REG["AgentRegistry.get()<br/>获取已注册 Agent"]
    end

    subgraph Harness["2. Harness 调度外骨骼 (harness)"]
        REG --> RUNNER["HarnessRunner.execute()<br/>全局超时 / 步数上限 / run_config (支持 Sandbox 双模)"]
        RUNNER --> GUARD{"InputGuardrail<br/>安全护栏校验"}
        GUARD -- "触发拦截" --> TRIP["status = guardrail_tripped"]
        GUARD -- "校验通过" --> TRACE["开启 SDK trace()<br/>注入元数据"]
    end

    subgraph Loop["3. SDK 原生 Agent Loop (Runner.run + Hooks)"]
        TRACE --> LLM_HOOK["HarnessRunHooks.on_llm_start<br/>step_index += 1"]
        LLM_HOOK --> LLM["LLM 思考与决策"]
        LLM --> DECIDE{"stop_reason / 决策"}
        DECIDE -- "Handoff" --> HANDOFF["切换子 Agent<br/>on_handoff 计数"]
        HANDOFF --> LLM_HOOK
        DECIDE -- "end_turn 完成" --> END_LOOP["跳出 Loop<br/>汇总 Token 消耗"]
        LLM -. "超时 / 超步数 / 异常" .-> BREAKER["熔断兜底<br/>timeout / max_turns_exceeded / error"]
    end

    subgraph Tools["4. 工具与老项目零侵入适配层 (tools)"]
        DECIDE -- "tool_use" --> TOOL_START["on_tool_start 计时"]
        TOOL_START --> SAFE["@function_tool + @safe_tool"]
        SAFE --> NEW_T["新业务异步工具"]
        SAFE --> LEGACY["call_legacy_sync()<br/>线程池包装老系统同步代码"]
        NEW_T --> WRAP["异常转 [TOOL_ERROR] 自愈<br/>truncate_tool_output 防上下文爆仓"]
        LEGACY --> WRAP
        WRAP --> TOOL_END["on_tool_end<br/>统计 Tool 耗时与报错率"]
        TOOL_END -- "结果写回上下文，进入下一轮" --> LLM_HOOK
    end

    subgraph Obs["5. 调度监控可观测底座 (observability)"]
        END_LOOP --> FINALLY["finally 统一收口<br/>重置 contextvars"]
        TRIP --> FINALLY
        BREAKER --> FINALLY

        FINALLY --> METRICS["产出 RunMetrics<br/>logs/agent_metrics.jsonl"]
        TRACE -. "MonitorTracingProcessor" .-> TRACES["全链路 Trace & Span<br/>logs/agent_traces.jsonl"]
        CTX -. "contextvars 自动注入" .-> LOGS["structlog 结构化 JSON 日志<br/>自带 trace_id / run_id / step_index"]
        FINALLY --> RES["返回标准 HarnessRunResult"]
    end

    classDef entry fill:#e8f4fd,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef harness fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
    classDef loop fill:#ede9fe,stroke:#7c3aed,stroke-width:1.5px,color:#4c1d95
    classDef tools fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
    classDef obs fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#0f172a
    classDef warn fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px,color:#7f1d1d

    class REQ,CTX,REG entry
    class RUNNER,GUARD,TRACE harness
    class LLM_HOOK,LLM,DECIDE,HANDOFF,END_LOOP loop
    class TOOL_START,SAFE,NEW_T,LEGACY,WRAP,TOOL_END tools
    class FINALLY,METRICS,TRACES,LOGS,RES obs
    class TRIP,BREAKER warn

```


## 二、脚手架全景：包含了哪些核心功能与作用？

整套脚手架采用清晰的分层目录结构，将“跨项目复用的外骨骼”**与**“具体业务代码”彻底解耦：

```text
agent-harness-scaffold/
├── AGENT.md                                # AI 编程助手宪法（放在根目录，自动生效）
├── pyproject.toml                          # 依赖与构建配置（Python >= 3.11）
├── docs/
│   └── AGENT_SPEC.md                       # 架构规范与调度监控观测数据契约
├── .agent/
│   └── skills/
│       └── agent-harness-architect/
│           └── SKILL.md                    # 新建/老项目改造引导 Skill
├── src/
│   └── agent_app/
│       ├── core/                           # 配置与 contextvars 透传上下文
│       ├── observability/                  # JSON 日志、SDK TracingProcessor、RunMetrics
│       ├── harness/                        # 统一调度 Runner（支持 RunConfig/Sandbox）、RunHooks、Guardrails
│       ├── tools/                          # @safe_tool 异常转感知、输出截断、老代码适配器
│       ├── agents/                         # AgentRegistry、普通示例 Agent 与 Sandbox 自愈 Agent
│       └── main.py                         # 启动入口示例
├── examples/
│   └── sandbox_api_self_heal/              # API 自动化测试自愈最小 Sandbox 示例
│       ├── app_under_test.py               # 模拟被测接口模块
│       ├── test_api_contract.py            # 故意过时的 pytest 契约用例
│       └── run_self_heal.py                # HarnessRunner + SandboxAgent 运行入口
├── legacy_code_example.py                  # 老项目存量同步代码示例（零修改）
└── tests/
    └── unit/
        ├── test_tools_and_context.py       # 工具与上下文单元测试
        └── test_harness_sandbox.py         # Sandbox 与 RunConfig 集成单元测试
```

它的价值真正落在运行时的五大核心能力上：

### 1. AI 协作双保险：`AGENT.md` + 架构引导 `SKILL.md`
脚手架根目录内置了 `AGENT.md`，明确了架构铁律（如禁止手写裸 Loop、禁止业务层绕过 Harness 直接调 `Runner.run`、禁止使用 `print()`）。同时在 `.agent/skills/` 下封装了 `agent-harness-architect` Skill，内置**新项目搭建（模式 A）、老项目改造（模式 B）、架构体检（模式 C）**三套标准 SOP 与交付自检清单。以后再让 AI 写代码，不用反复口头叮嘱，它自己就会按规范出活。

### 2. 统一调度外骨骼：`HarnessRunner` + `Hooks` + `Guardrails`
- **统一收口（`HarnessRunner.execute`）**：集中管理 `max_turns`（最大推理轮数）、`timeout_seconds`（全局超时）与可选 `run_config: RunConfig | None = None`（透传给 `Runner.run()`，并自动在启动日志中标记 `sandbox_enabled`）；自动捕获超步数、护栏拦截、超时等异常并转化为标准 `HarnessRunResult` 返回给上层 API，业务代码永远不用处理乱七八糟的 SDK 底层异常。
- **生命周期切片（`HarnessRunHooks`）**：挂载在 SDK 的 `on_agent_start`、`on_llm_start`、`on_tool_start/end`、`on_handoff` 节点上，实时递增 `step_index`（记录当前是第几轮 Loop），精确统计每个工具的调用次数、耗时和错误数；同时兼容结构化非字符串工具返回值，确保沙箱内置工具（如 `exec_command`、`apply_patch`）也能稳定入库。
- **安全护栏（`Guardrails`）**：内置 `basic_safety_guardrail` 输入护栏，在进入 LLM 前拦截明显的提示词注入与高危指令（如 `drop table`、`rm -rf /` 等），并支持按业务随时扩展。

### 3. 工具自愈与防爆仓：`@safe_tool` + 上下文截断
在 Agent Loop 中，传统代码“遇到报错就抛异常崩溃”的做法体验极差。脚手架在 `tools/base.py` 中提供了 `@safe_tool` 装饰器，实现了两个关键机制：
- **异常转感知**：捕获工具执行异常，将其格式化为 `[TOOL_ERROR]` 提示文本返回给模型，不炸断循环，让 LLM 在下一轮 Loop 中自己修正参数或换个方案重试。
- **超长输出截断**：通过 `truncate_tool_output` 限制单次工具返回的最大字符数（默认 4000 字符），防止一次数据库误查或大段日志瞬间撑爆上下文窗口。

### 4. 为调度监控铺路：全链路可观测性底座
这是为了后续搭建 **Agent 调度监控平台** 提前埋好的核心基础设施，包含三件套：
- **全链路 ID 透传（`contextvars`）**：在 `core/context.py` 中定义强类型 `AgentContext`，自动生成符合 SDK 规范的 `trace_id`（`trace_<32位hex>`）与 `run_id`，通过 Python `contextvars` 自动穿透异步协程、Hook 与老项目同步代码。
- **结构化 JSON 日志（`structlog`）**：项目中任意位置调用 `get_logger(__name__)`，日志都会自动带上 `service`、`trace_id`、`run_id`、`agent_name` 和 `step_index`，排查死循环和慢请求一目了然。
- **Trace 与 Metrics 标准落盘**：通过自定义 `MonitorTracingProcessor` 接管 SDK 原生 Span 输出到 `logs/agent_traces.jsonl`；每次执行结束自动产出标准 `RunMetrics`（包含任务终态 `status`、总轮数、总耗时、Token 消耗、Handoff 次数及各 Tool 健康度）写入 `logs/agent_metrics.jsonl`，未来可直接无缝切到 Kafka、Prometheus 或自研监控大盘。

### 5. 统一服务发现：`AgentRegistry`
所有业务 Agent（包括普通 `Agent` 与 `SandboxAgent`）在定义时都会注册到 `AgentRegistry`，方便未来接入统一调度中心时实现动态发现、路由与版本管理。

### 6. 双模统一：原生支持 Sandbox Agents（工作区执行与自愈闭环）
OpenAI Agents SDK 的 `SandboxAgent` 并非另一套框架，而是直接复用原有的 `Runner`、Guardrails、Hooks 与 Tracing 体系。借此，脚手架在不推倒重来的前提下实现了优雅的**双模统一**：
- **轻量模式（普通 `Agent` + `run_config=None`）**：适合日常问答、Wiki 检索、固定接口调度等场景，零额外沙箱开销。
- **沙箱模式（`SandboxAgent` + `RunConfig(sandbox=SandboxRunConfig(...))`）**：为 Agent 挂载声明式工作区（`Manifest`），开箱获得 Shell 执行、文件系统 `apply_patch`、上下文压缩（Compaction）与长期记忆能力；本地调试用 `UnixLocalSandboxClient`，生产环境只需替换客户端为 `DockerSandboxClient` 或云端沙箱，业务调度代码零改动。

---

## 三、这套脚手架适合哪些场景？

- **从 0 到 1 启动生产级 Python Agent 项目**：不想被重型黑盒框架绑死，希望基于官方 OpenAI Agents SDK 保持轻量可控，同时开箱就具备超时熔断、护栏与观测能力。
- **存量老系统渐进式 AI 化重构**：手里有一堆跑得很稳的同步脚本、DB 查询或 FastAPI/Django 接口，想用 AI 接管复杂编排与意图理解，但又不敢推倒重写。
- **需要“修改 + 执行 + 验证”闭环的测试与工程任务**：如 Agent Eval Harness 评测、API/UI 自动化测试自愈、日志根因排查或全库文档巡检，直接切换 Sandbox 模式即可在隔离工作区里自主改文件、跑测试并交付真实产物。
- **有企业级运维与监控诉求的团队**：不仅要让 Agent 跑起来，还要清楚知道每次调用花了多少 Token、走了几轮 Loop、哪个 Tool 报错率飙升，为后续建设调度监控平台沉淀标准数据契约。

---

## 四、实战指南 1：新项目如何开箱即用？

启动一个新项目只需要四步，全程不到 5 分钟：

**第 1 步：初始化环境与配置**
```bash
cp .env.example .env
# 在 .env 中填入 OPENAI_API_KEY，按需调整 DEFAULT_MODEL 和 DEFAULT_MAX_TURNS
uv sync   # 或 pip install -e ".[dev]"
```

**第 2 步：编写业务工具与 Agent**
在 `src/agent_app/tools/` 下用 `@function_tool` + `@safe_tool` 定义业务原子能力；在 `src/agent_app/agents/` 下装配指令、工具和护栏，并注册到 `AgentRegistry`：

```python
order_agent = AgentRegistry.register(
    Agent[AgentContext](
        name="OrderSupportAgent",
        model=settings.default_model,
        instructions="你是订单客服专家，遇到查询必须调用工具获取真实数据...",
        tools=[query_order_tool],
        input_guardrails=[basic_safety_guardrail],
    )
)
```

**第 3 步：通过 Harness 统一入口执行**
无论是 FastAPI 接口、CLI 还是 MQ 消费者，统一构造 `AgentContext` 并调用 `HarnessRunner.execute()`：

```python
ctx = AgentContext(tenant_id="shop-01", user_id="user-42")
result = await HarnessRunner.execute(
    agent=AgentRegistry.get("OrderSupportAgent"),
    user_input="帮我查一下订单 ORD-10086 的当前状态",
    context=ctx,
)
```

**第 4 步：直接验收监控数据**
跑完示例后，控制台会自动打印带 `trace_id` 和 `step_index` 的 JSON 日志，同时 `logs/agent_traces.jsonl` 与 `logs/agent_metrics.jsonl` 中已经落盘了完整的调用链和指标数据。

---

## 五、实战指南 2：老项目如何零侵入改造与优化？

老项目改造最忌讳“掀桌子重写”。这套脚手架内置了**绞杀者模式（Strangler Fig）**的渐进式改造路径：

**第 1 步：把“外骨骼”直接拷进老项目**
将脚手架中的 `AGENT.md`、`.agent/skills/agent-harness-architect/SKILL.md` 以及 `src/agent_app/` 下的 `core/`、`observability/`、`harness/`、`tools/base.py` 拷贝到老项目目录中。原有业务代码一行不用动。

**第 2 步：唤醒 Skill，先出《改造映射清单》再写代码**
让 AI 编程助手读取 `SKILL.md` 并进入**模式 B（老项目渐进式改造）**，扫描存量代码，将老逻辑精准映射到新架构的四层：

| 老项目存量代码形态 | 改造目标落点 | 处理策略 |
| :--- | :--- | :--- |
| 确定性的 DB 查询、第三方 API、计算脚本 | `tools/` 下的 `@function_tool` | 保留原函数不动，用 `@safe_tool` + `call_legacy_sync` 无侵入包装 |
| 脆弱的 `if-else` 多分支路由 / 人工编排 | `agents/` 下的 Agent 指令 + `handoffs` | 转为由 LLM 自主决策的 Agent Loop |
| 权限校验、参数风控、敏感词过滤 | `harness/guardrails.py` | 抽离为统一的输入/输出护栏 |
| 散落的 `logging` / `print` / 手写计时 | `observability/` + `HarnessRunHooks` | 接入 `contextvars` 透传 `trace_id`，统一产出指标 |

**第 3 步：用适配器零修改包装老同步函数**
老项目里通常充斥着大量阻塞式同步函数（比如老 ORM 查询、同步 requests 调用）。脚手架专门提供了 `call_legacy_sync`（底层基于 `asyncio.to_thread`），既能把阻塞调用放到线程池防止卡死异步事件循环，又能自动保留 `contextvars` 里的 `trace_id`：

```python
@function_tool
@safe_tool
async def query_order_tool(
    ctx: RunContextWrapper[AgentContext], order_id: str
) -> dict:
    """查询历史订单的物流与履约状态（适配老系统接口）。"""
    return await call_legacy_sync(legacy_query_order_status, order_id)
```

像上面这样，哪怕老函数 `legacy_query_order_status` 内部校验不通过抛出了 `ValueError`，`@safe_tool` 也会把它拦截并转成 `[TOOL_ERROR]` 告诉模型，让模型在下一轮自动修正参数重试，老代码本身实现真正的“零修改复用”。

**第 4 步：入口灰度切流，用数据说话**
在老接口路由层加一个灰度开关：小流量切入 `HarnessRunner.execute()`，大流量继续走老逻辑。直接对比 `agent_metrics.jsonl` 里的耗时、成功率、工具报错率和 Token 成本，确认稳定后再逐步放量。

---

## 六、实战指南 3：启用 Sandbox 模式（API 自动化测试自愈示例）

当任务需要“看代码 → 跑测试 → 改文件 → 再验证”的真实闭环时，可以直接在现有 Harness 底座上启用 Sandbox 模式。脚手架已经在 `src/agent_app/agents/sandbox_api_test_agent.py` 和 `examples/sandbox_api_self_heal/` 中内置了一个最小可运行示例。

这个示例模拟了一个典型的测试回归场景：被测接口 `get_user_profile` 将返回字段从 `user_name` 升级为 `username`，导致存量用例 `test_api_contract.py` 断言失败。

**第 1 步：用 `SandboxAgent` + `Manifest` 声明工作区**
通过 `LocalDir` 把本地测试目录挂载到沙箱的 `tests/` 目录，同时复用脚手架原有的安全护栏与模型配置：

```python
from pathlib import Path
from agents import RunConfig
from agents.sandbox import Manifest, SandboxAgent, SandboxRunConfig
from agents.sandbox.entries import LocalDir
from agents.sandbox.sandboxes.unix_local import UnixLocalSandboxClient

agent = SandboxAgent[AgentContext](
    name="ApiTestSelfHealerAgent",
    model=settings.default_model,
    instructions="运行 pytest 检查状态，若因接口契约变更导致失败，使用 apply_patch 修复测试并复跑验证。",
    default_manifest=Manifest(entries={"tests": LocalDir(src=Path(test_workspace).resolve())}),
    input_guardrails=[basic_safety_guardrail],
)

run_config = RunConfig(
    sandbox=SandboxRunConfig(client=UnixLocalSandboxClient(), cwd="tests")
)
```

**第 2 步：沿用 `HarnessRunner.execute()` 统一调度**
业务调用方式与普通 Agent 完全一致，只需多传一个 `run_config` 参数，`trace_id`、超时熔断、工具耗时统计和 `RunMetrics` 落盘全部自动生效：

```python
result = await HarnessRunner.execute(
    agent=AgentRegistry.register(agent),
    user_input="运行当前测试目录下的 pytest，定位失败原因并修复过时的测试用例，确保全部通过。",
    context=AgentContext(tenant_id="qa-lab", user_id="qa-01"),
    max_turns=12,
    timeout_seconds=120.0,
    run_config=run_config,
)
```

**第 3 步：运行单测与端到端自愈示例**
```bash
# 运行全部单元测试（含 RunConfig 透传与 Hooks 兼容性验证，无需 API Key）
uv run pytest tests/unit -v

# 配置 OPENAI_API_KEY 后运行 API 自动化测试自愈闭环
uv run python examples/sandbox_api_self_heal/run_self_heal.py
```

后续迁移到 CI 或并发评测环境（如 Eval Harness）时，只需把 `UnixLocalSandboxClient()` 切换为 `DockerSandboxClient`，即可获得容器级强隔离，调度层代码无需任何改动。

---

做 Agent 应用开发，前期比拼的是谁能把 Demo 跑通，中后期真正拉开差 A距的，是谁能把大模型的“非确定性”关进稳定、可观测、可调度的工程笼子里。把这套 `OpenAI Agents SDK + Harness + Sandbox 双模 + 观测底座` 沉淀成统一脚手架和 Skill 之后，无论是轻量业务改造还是重度测试自愈闭环，我终于可以把精力从“反复教 AI 写框架代码和补埋点”里解放出来，真正聚焦在业务场景和调度监控体系本身。

---

`#AI工程化` `#Agent架构` `#OpenAI-Agents-SDK` `#Harness` `#SandboxAgents` `#Python脚手架` `#可观测性`
