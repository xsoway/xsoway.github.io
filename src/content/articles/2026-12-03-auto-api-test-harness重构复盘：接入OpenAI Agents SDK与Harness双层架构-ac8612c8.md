---
title: "auto-api-test-harness 重构复盘：从单轮 Prompt 到 OpenAI Agents SDK + Harness + AgentLoop"
created: "2026-12-03"
tags: ["- Agent"]
category: "- Alan の开源"
published: true
---

# auto-api-test-harness 重构复盘：从单轮 Prompt 到 OpenAI Agents SDK + Harness + AgentLoop

> 项目仓库：[https://github.com/xsoway/auto-api-test-harness](https://github.com/xsoway/auto-api-test-harness)
> 发布版本：[v2.0.0 Release](https://github.com/xsoway/auto-api-test-harness/releases/tag/v2.0.0)
> 官方主页：[https://xsoway.github.io/auto-api-test-harness/](https://xsoway.github.io/auto-api-test-harness/)
> 本次提交基线：`75599fc`（离线回归从 698 passed 扩充至 728 passed）

11 月发第一版 `auto-api-test-harness` 时，核心定位是把 OpenAPI 契约、YAML 用例、pytest 回归和失败演进串起来。底座跑得很稳，698 条离线测试在 `LLMOFF=1` 下十几秒就能跑完。

但真拿这套框架去对照“AI Agent 驱动 API 自动化测试”的要求，复盘代码时很快就暴露出几个绕不开的短板：

1. **名义上是 Agent，底层其实是单轮 `chat.completions` 封装**：`src/ah/llm/agents.py` 里的 `AgentTriage`、`AgentHeal`、`AgentDataGen` 和 `src/ah/core/dispatch.py` 的 `IntentRouter`，本质上都是把上下文拼成一段 Prompt 调一次 `judge()`。模型不能按需调工具去查历史记录、拉用例定义、做桩复现，遇到复杂失败只能凭单次上下文硬猜。
2. **缺少拦住“AI 放大假绿”的硬门禁**：以前遇到 0 断言用例或只验 `status_code == 200` 的“绿壳用例”，缺少收集期的机械阻断；自愈环节也没有硬护栏防止模型为了凑通过而删掉原有业务断言。
3. **测试报告偏重框架展示，不够贴近 API 测试阅读习惯**：旧版报告把 28 项框架能力表铺在主屏，信息密度和视觉层次偏重，接口方法、请求/响应抽屉、AgentLoop 运行与调度日志没有自然融在一起。

于是这次按 **架构定稿 → 阶段 1（固底）→ 阶段 2（接 SDK 与 AgentLoop）→ 阶段 3（横向扩展与自评测）→ 报告重构** 的顺序，做了一次完整升级。下面把与第一版的差异、设计方案、开发踩坑、实操命令和报告形态完整记录下来。

---

## 一、与第一版的核心区别

| 维度 | 第一版（v0.1.0，698 passed） | 重构版（v2.0.0+，728 passed） |
|---|---|---|
| **Agent 框架** | 原始 `openai` SDK 单轮 `chat.completions` 封装 | 接入官方 **`openai-agents`（0.26.2）**，支持多轮 Tool-Use、原生 Handoffs、Guardrails、RunHooks 与 **Sandbox Agents** |
| **执行与工作区** | 固定流水线外循环（`AutoEvolutionLoop`） | 支持 **`react` / `pipeline`** 双模式 + **`SandboxAgent`**（Manifest 工作区 / Shell / `apply_patch` / 延迟加载 Skills / 项目 Memory） |
| **工具与权限** | 无统一 Agent 工具网关 | 三层权限 `@function_tool`（L0 只读 / L1 受控桩执行 / L2 提案写 `drafts/`）+ 权限只收窄不扩权 |
| **安全与反幻觉护栏** | 依赖 Prompt 软约束 | 4 类 SDK 级 **Input/Output Guardrails**：密钥拦截、禁删断言、反幻觉契约路径、同快照证据引用 |
| **验真与机械门禁** | 基础三字段回执 | 新增 **3 类假通过检测器**（零断言/陈旧结果/失败缺证据）、**快照锁定失败包**、Pytest `--strict-review` 硬门禁与 YAML 同口径门禁 |
| **契约与故障能力** | 基础 OpenAPI 骨架导入与 HAR 解析 | 新增 **HAR 三态关联率门禁**、**OpenAPI Diff 分级 + 2×2 版本兼容矩阵（`UNASSESSED` 铁律）**、**单变量故障注入中间件** |
| **自身质量评测** | 仅靠功能单测 | 新增 **独立故障注入 Agent 评测集**（7 类注入故障，独立 Evaluator 检出率 7/7） |
| **HTML 测试报告** | 绿色侧栏 + 28 项能力表铺屏 | 重构为 **Paper & Anchor 暖纸 API 测试报告**（HTTP 方法徽章表 + 抽屉检视 + 紧凑横向延迟图 + 测试设计 + AgentLoop 状态 + 垂直时间轴监控日志） |

---

## 二、总体设计方案：确定性 Harness + OpenAI Agents SDK AgentLoop

这次重构最核心的架构决策只有一句话：**不让 Agent 取代确定性 Harness，而是让 Harness 成为 AgentLoop 的物理围栏**。

```mermaid
flowchart TB
    subgraph ENTRY["入口层"]
        CLI["ah CLI / ah agent (rca / heal / run)"]
        PYTEST["pytest 插件 + --strict-review 机械门禁"]
    end

    subgraph LOOP["AgentLoop 层 (openai-agents SDK · src/ah/agent_loop/)"]
        COORD["CoordinatorAgent<br/>意图理解 + 原生 Handoffs"]
        RCA["RCAAgent<br/>证据索引 5 类归因"]
        HEAL["HealAgent<br/>桩验证自愈提案"]
        AUTH["AuthorAgent<br/>契约驱动补测"]
        IG["InputGuardrail<br/>明文密钥拦截"]
        OG["OutputGuardrail<br/>禁删断言 / 反幻觉 / 证据引用"]
        HOOKS["HarnessRunHooks<br/>工具链追踪 -> llm_detail.jsonl"]
    end

    subgraph HARNESS["确定性 Harness 底座 (src/ah/harness/ + src/ah/core/)"]
        TOOLS["@function_tool 工具网关<br/>L0 只读 / L1 桩执行 / L2 提案写 drafts/"]
        ORCH["Orchestrator / HTTPClient / FaultTransport"]
        RCPT["三字段回执 + 假通过检测 + 快照失败包"]
        GATE["Pytest & YAML 机械门禁"]
    end

    CLI --> IG --> COORD
    PYTEST --> GATE --> ORCH
    COORD -->|handoff| RCA & HEAL & AUTH
    RCA & HEAL & AUTH --> OG
    RCA & HEAL & AUTH <--> TOOLS
    TOOLS --> ORCH & RCPT & GATE
    HOOKS --> ORCH
```

设计时立了四条硬边界（完整设计文档见仓库 [docs/designs/openai-agents-harness-loop.md](https://github.com/xsoway/auto-api-test-harness/blob/main/docs/designs/openai-agents-harness-loop.md)）：

1. **先固 Harness，再接 AgentLoop**：如果底层还允许“0 断言用例判 PASS”或“跨运行拼日志”，接入自主 Agent 只会把假绿和幻觉放大。所以必须先落阶段 1，再接阶段 2。
2. **写操作永远只是 Proposal**：Agent 调用 `propose_case_patch` 或 `create_defect_draft` 时，只允许往项目 `drafts/` 写带 `requires_human_approval: true` 的 JSON 草案，绝不直接改写 `data/*.yaml`。
3. **权限只收窄、不放宽**：`narrow_tools(base_tools, allowed_names)` 只做交集裁剪，运行时配置不能给 Agent 临时扩权。
4. **`LLMOFF=1` 零网络承诺不破**：实现严格遵循 `agents.Model` 协议的 `DeterministicMockModel`，支持脚本化多轮 Tool-Call 与结构化输出，确保全套 728 条测试（含真实 `UnixLocalSandboxClient` 沙箱单测）在断网环境下照样全绿。

---

## 三、本次新增功能全拆解

### 阶段 1：三字段回执加固、快照失败包与机械门禁

1. **三字段回执 + 3 类假通过检测器（`src/ah/core/receipt.py`）**
   - `build_verification_receipt` 新增 `snapshot_id`，与本次运行强绑定。
   - 新增 `validate_receipt(receipt, commit_at=...)`，机器拦截三类假通过：
     - `zero_assertion_pass`：回执宣称 `PASS` 但通过断言数为 0 → 强制降级 `UNVERIFIED`；
     - `stale_result`：回执结束时间 `ended_at` 早于代码提交时间 `commit_at` → 降级 `STALE`；
     - `missing_failure_evidence`：失败回执没有可读回的证据路径 → 降级 `NEEDS_HUMAN_REVIEW`。
2. **快照锁定自包含失败包（`src/ah/core/receipt.py`）**
   - `build_failure_bundle` / `write_failure_bundles` 将失败步、前后相邻步摘要、失败断言与证据指针打包锁定在单一 `snapshot_id` 下。
   - `verify_bundle_snapshot` 与 `merge_bundle_evidence` 在检测到不同 `snapshot_id` 时直接抛 `SnapshotMismatchError`，杜绝 Agent 拼凑不同运行日志产生幻觉。
3. **Pytest 与 YAML 双侧机械门禁（`src/ah/core/plugin.py`、`src/ah/quality/health.py`）**
   - 注册 `@pytest.mark.review("assert-valid", "data-real", "attributable")` 标记。
   - 新增 `--strict-review`（收集期缺少必需标签自动 `skip`）、`--strict-review-tags` 与 `--strict-review-fail-on-skip`（有缺失标签 `skip` 时以退出码 `4` 阻断 CI，默认关闭不破坏存量测试）。
   - YAML 侧同步新增 `check_case_mechanical_gate(case)`，对单条用例做同口径三维度静态校验。

### 阶段 2：OpenAI Agents Python SDK 接入（`src/ah/agent_loop/`）

1. **模型适配与离线 Mock（`runtime.py`）**
   - 真实模式通过 `OpenAIChatCompletionsModel` + `AsyncOpenAI(base_url=...)` 兼容 OpenRouter 及任意 OpenAI 兼容端点，按档位路由 `model_cheap` / `model_strong`。
   - `LLMOFF=1` 或无 Key 时自动关闭远程 Tracing 并切换为 `DeterministicMockModel`。
2. **三层权限工具网关（`src/ah/harness/tools.py`）**
   - **L0 只读**：`get_execution_summary`、`get_failure_bundle`、`get_case_definition`、`query_history_runs`、`check_case_gate`。
   - **L1 受控执行**：`run_case_stub`（在隔离副本上下文中用桩试跑，返回标准三字段回执）。
   - **L2 提案写操作**：`propose_case_patch`、`create_defect_draft`。
3. **4 个专职 Agent + 4 道硬性 Guardrails（`agents.py`、`guardrails.py`、`loop.py`）**
   - `CoordinatorAgent` 通过原生 `handoffs` 分派 `RCAAgent`、`HealAgent`、`AuthorAgent`。
   - `secret_input_guardrail`：在请求进入模型前拦截明文 `Bearer` Token、`sk-` 密钥与 `api_key`。
   - `assertion_preservation_guardrail`：对比修复前后 `case.assert_`，只要删除或弱化了原有 `status_code` / `jsonpath` / `schema` 断言，立即触发 tripwire 拦截。
   - `evidence_citation_guardrail`：要求 `RCAReport` 必须匹配当前 `snapshot_id` 且非降级时具备 `evidence_refs`。
   - `anti_hallucination_case_guardrail`：拦截 `AuthorAgent` 捏造 OpenAPI 中不存在的路径或生成仅验状态码的绿壳用例。
   - `AgentLoopRunner` 统一支持 `react` 与 `pipeline`（0 工具、`max_turns=1`）双模式，捕获 `MaxTurnsExceeded` 与 Guardrail 拦截，优雅返回 `status="degraded"|"blocked"`。
   - 新增统一 CLI 入口：`ah agent rca`、`ah agent heal`、`ah agent run`。
4. **Sandbox Agents 隔离工作区扩展（`src/ah/agent_loop/sandbox.py`）**
   - 直接复用 `openai-agents==0.26.2` 内置的 `agents.sandbox` 模块，实现普通 `Agent`（轻量 RCA/摘要，零开销）与 `SandboxAgent`（写→跑→修重度闭环）双模统一：只需在 `AgentLoopRunner.run_async` 中透传可选 `run_config: RunConfig | None = None`，现有 Hooks、Guardrails 与监控全套复用。
   - **声明式工作区 `Manifest`**：`build_project_manifest()` 自动挂载 `project/`、`drafts/`、`memories/` 及可选 `openapi.yaml` / `failure_bundle.json`，自动剥离含 `KEY/TOKEN/SECRET/PASSWORD` 的敏感环境变量。
   - **原生 Capabilities 组合**：`Filesystem` + `Shell` + `Compaction` + **延迟加载 `Skills`**（通过 `LocalDirLazySkillSource` 直接挂载仓库内置 `skills/auto-api-test-harness/`，写 YAML 时按需读字段规范）+ **项目级 `Memory`**（`memories/MEMORY.md` 沉淀 Token 获取方式、禁删账号等项目经验）。
   - **本地 / Docker 零代码切换**：`--backend local`（`UnixLocalSandboxClient`）与 `--backend docker`（`DockerSandboxClient`），CLI 新增 `ah agent sandbox author` 与 `ah agent sandbox heal`。

### 阶段 3：HAR 关联门禁、2×2 版本兼容矩阵、单变量故障注入与独立评测集

1. **HAR 三态关联门禁（`src/ah/scenario/capture.py`）**：过滤 `""`/`0`/`1`/`true`/`false` 常见值噪声，支持同义词组（`userId ↔ buyerId/ownerId`、`orderId ↔ tradeId` 等），按字段标定 `exact / semantic / failed` 并输出关联率门禁（`≥80%` 绿灯自动跑、`50–80%` 黄灯抽检、`<50%` 红灯阻断 CI）。
2. **OpenAPI Diff 分级与 2×2 版本兼容矩阵（`src/ah/predict/contract.py`）**：`diff_openapi_specs` 输出带 `AVC-01`~`AVC-08` 编号的 `Breaking / Warning / Info` 分级发现（仅 `Breaking` 阻断 CI）；`build_version_compat_matrix` 强制要求缺乏实测样本或兼容策略的跨版本格（`Old×New` / `New×Old`）标为 `UNASSESSED`，禁止默认假定兼容。
3. **单变量故障注入中间件（`src/ah/harness/fault.py`）**：`FaultRule` 强约束每次只变异一个变量（状态码 / 业务码 / 空列表 / 缺字段 / 枚举覆盖），对 `/graphql` 强制要求声明 `operation_name` 防止全局污染；`FaultTransport` 支持 `with transport.inject(rule):` 作用域注入及 `verify_recovery()` 卸载后恢复因果验证。
4. **独立故障注入 Agent 评测集（`src/ah/agent_loop/eval.py`、`tests/evals/test_agent_eval_harness.py`）**：独立 Evaluator 注入 7 类故障（`zero_assertion_pass`、`stale_receipt`、`cross_snapshot_stitch`、`secret_leak`、`assertion_weakening`、`hallucinated_path`、`green_shell_case`），校验 Harness 与 Guardrails 的真实检出率（当前 7/7 = 100%）。

---

## 四、开发过程与真实踩坑记录

整个重构分阶段推进，每做完一块就跑全量回归 + `ruff`，过程中踩到 4 个很典型的工程坑，都用单测钉死了：

1. **pytest 插件轻量桩兼容**：新增 `--strict-review` 时最初写了 `config.getoption(name, default=False)`，结果历史单测 `tests/test_plugin_filter.py` 里的轻量 `_Cfg` 桩只接收位置参数 `(self, name)`，直接报 `TypeError`。改为封装 `_getoption(config, name, default)` 兜底后，31 条插件与回执单测一次全过。
2. **`openai-agents` 0.26.2 严格 JSON Schema 限制**：`HealProposal` 与 `AuthorProposal` 包含自由结构的 `dict[str, Any]`（`proposed_request` / `proposed_assert`），SDK 默认 `strict_json_schema=True` 会直接抛 `UserError`。改用 `AgentOutputSchema(HealProposal, strict_json_schema=False)` 包装后，`HealAgent` 与 `AuthorAgent` 的结构化输出和 OutputGuardrail 全部跑通。
3. **`httpx.BaseTransport` 的 `response.request` 挂载时机**：写 `FaultTransport` 时直接读 `response.request`，在 `httpx.MockTransport` 下触发了 `RuntimeError: The request instance has not been set on this response`——因为 `httpx.Client` 是在 `handle_request()` 返回之后才挂载 `_request` 的。改为把 `handle_request` 收到的 `request` 显式透传给 `mutate_response(..., request=request)` 后彻底解决。
4. **HTML 报告的四轮迭代**：前两版照搬了多栏 AI 评测仪表盘和 8 标签页结构，实看下来冗余严重、监测时间图太大、不像接口自动化测试报告。最终回归 **Paper & Anchor 暖纸 API 测试报告** 定位：顶部 4 指标 + 主体 HTTP 方法徽章用例表与展开抽屉 + 紧凑横向延迟分布 SVG（每行 `17px`）+ 测试设计、AgentLoop 运行状态与暖纸垂直时间轴调度日志，既清爽又不丢 Agent 观测信息。同时为了兼容 HTML 安全转义单测，把内嵌 JSON 的 `<`/`>` 转义为 `\u003c`/`\u003e`，内嵌 Markdown 放进 `<textarea hidden>` 并做 `| e` 转义。
5. **`agents.sandbox` 的路径授权与环境变量模型**：首次在 `tmp_path` 跑 `UnixLocalSandboxClient` 时，SDK 内置安全边界拒绝了不在当前 `cwd` 下的 `LocalDir` 挂载（`LocalDirReadError`），且 `Manifest.environment` 要求显式传入 `Environment(value={k: EnvEntry(value={"type": "str", "value": v})})` 而非普通 dict。补齐显式 `SandboxPathGrant` 与 `StrEnvValue` 构造后，5 条真实本地沙箱集成测试（含 `exec_command` 工具调用与 Guardrails 拦截）全部一次跑通。

---

## 五、实操示例（全部支持 `LLMOFF=1` 零网络运行）

### 1. 安装依赖与全量离线回归

```bash
uv sync --locked --extra all
LLMOFF=1 AH_LOCAL_OBS=0 AH_TRACE_ENABLED=0 uv run --locked pytest -q -p no:cacheprovider tests projects/demo
```

预期输出：**`728 passed`**（`tests/` 724 条 + `projects/demo` 4 条），同时在 `projects/demo/report/` 生成 `report.html`、`report.md`、`report.json` 与 `run.log`。

### 2. 开启 Pytest 机械门禁拦截绿壳用例

```bash
# 未标注 @pytest.mark.review("assert-valid", "data-real", "attributable") 的用例将被 skip
# 叠加 --strict-review-fail-on-skip 在 CI 中以退出码 4 硬阻断
LLMOFF=1 AH_LOCAL_OBS=0 uv run --locked pytest -q projects/demo --strict-review --strict-review-fail-on-skip
```

### 3. 调用 OpenAI Agents SDK AgentLoop（RCA / 自愈 / 协调）

```bash
# 证据索引式根因分析（支持 --mode react 或 --mode pipeline）
LLMOFF=1 AH_LOCAL_OBS=0 uv run --locked ah agent rca demo --snapshot snap-demo-1 --mode react --json

# 带「禁删断言」护栏的自愈提案（仅向 drafts/ 写草案，不直接修改用例）
LLMOFF=1 AH_LOCAL_OBS=0 uv run --locked ah agent heal demo users_single --json

# CoordinatorAgent 通过原生 Handoffs 自主分派
LLMOFF=1 AH_LOCAL_OBS=0 uv run --locked ah agent run demo "排查本次失败并定位根因" --json

# SandboxAgent 隔离工作区（挂载项目/契约/延迟加载 Skills/长期记忆 Memory，支持 local/docker）
LLMOFF=1 AH_LOCAL_OBS=0 uv run --locked ah agent sandbox author demo "补充库存不足负向用例" --backend local --json
LLMOFF=1 AH_LOCAL_OBS=0 uv run --locked ah agent sandbox heal demo users_single --backend local --json
```

配置 `OPENROUTER_API_KEY`（或任意 OpenAI 兼容网关环境变量）并去掉 `LLMOFF=1` 后，同一条命令即切换为真实模型驱动。

### 4. 运行故障注入 Agent 评测集

```bash
LLMOFF=1 AH_LOCAL_OBS=0 AH_TRACE_ENABLED=0 uv run --locked pytest -q -p no:cacheprovider \
  tests/test_stage1_harness_gates.py \
  tests/test_stage2_agent_loop.py \
  tests/test_sandbox_agents.py \
  tests/test_stage3_extensions.py \
  tests/evals/test_agent_eval_harness.py
```

---

## 六、新版 API 测试报告展示

运行 `projects/demo` 后，打开 `projects/demo/report/report.html`（单文件离线自包含，Paper & Anchor 暖纸锚青配色，零深黑底色），页面从上到下分为 5 个清晰区块：

1. **顶部汇总条**：标题、Base URL、Snapshot ID、`打印 PDF / 导出 CSV / Markdown / JSON` 按钮，下方是 4 张核心统计卡（通过率、响应断言数、P95 耗时、Flaky 数）与通过/失败比例进度条。
2. **接口用例明细表**：按 `状态 | HTTP 方法徽章（GET/POST/PUT/DELETE）+ 路径 | 用例名 | HTTP 状态码 | 断言数 | 耗时` 展示，带搜索框与状态下拉过滤；点击任意行直接展开双栏抽屉——左侧看 **Request & Response**，右侧看 **Assertions & Diagnostics**（失败项默认展开，自愈信息按「触发条件 / 原因 / 修复方案」结构化列出）。
3. **接口健康画像与运行分析**：左侧是压缩后的紧凑横向延迟分布内联 SVG 图 + P95/P99/Max 指标与历史趋势图；右侧是运行分析、自主演进轮次与 LLM 成本统计。
4. **测试设计 & AgentLoop 运行状态**：左卡列目标环境、HTTP 方法分布、执行口径与 Tier 0/1/2 分层门禁规则；右卡展示 AgentLoop 运行模式、演进采纳/拒绝数、自愈与 RCA 次数、护栏状态，并自动加载 `report_dir/llm_detail.jsonl` 中的最近 Agent 调用明细。
5. **Agent 监控 / 调度日志与能力附录**：暖纸色垂直时间轴呈现每条用例的 `调度启动 → 执行请求 → 门禁判定 → 调度完成` 轨迹（支持一键复制 Trace JSON）；28 项框架能力明细默认折叠在最底行，需要盘点能力覆盖时再展开。

> 注：离线 `projects/demo` 使用本地 `httpx.MockTransport` 桩运行，仅用于验证编排、变量提取、失败中止与报告生成，不代表真实线上业务验收。

---

## 标题候选（供公众号发布选择）

1. 《auto-api-test-harness 重构复盘：从单轮 Prompt 到 OpenAI Agents SDK + Harness + AgentLoop》
2. 《把 API 自动化测试框架接上 OpenAI Agents SDK：我是怎么先建门禁、再跑 AgentLoop 的》
3. 《从 698 到 728 条离线测试：开源 API 测试框架的 AgentLoop、Sandbox 与报告重构实录》
4. 《API 自动化测试接入 AgentLoop 踩坑记：防假绿门禁、禁删断言护栏与报告四轮改版》

---

**推荐标签**：`AI测试` `API自动化测试` `OpenAI Agents SDK` `AgentLoop` `Test Harness` `Pytest` `开源项目`
