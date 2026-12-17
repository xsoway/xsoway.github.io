---
title: "Autonomous Loops 与 Agent Harness 工程实践：从自主循环到可控的智能体系统"
created: "2026-12-16"
tags: ["KnowledgeBase","AgentLoop","AgentHarness","ECC","AI","QAT","自动化测试"]
category: "- Alan の分享"
published: true
---

# Autonomous Loops Skill：自主智能体循环工程

这个 Skill 讲的不是如何写 Prompt，也不是如何让 AI 不停地循环执行任务，而是**如何将 AI Agent 的自主执行能力，设计成一套可控、可验证、可恢复、可持续运行的工程化工作流。**

它涉及 Agent Loop、Agent Harness、多 Agent 协作、上下文工程、质量门禁和自主软件工程。

- 原文：[autonomous-loops/SKILL.md](https://github.com/affaan-m/ECC/blob/main/.kiro/skills/autonomous-loops/SKILL.md)
- 所属项目：[affaan-m/ECC](https://github.com/affaan-m/ECC)
- 前文记录：文档 541 行；从 v1.8.0 开始正式名称变更为 `continuous-agent-loop`，旧名称暂时保留用于兼容。本次整理未重新核验版本及行数。

## 一、这个 Skill 解决什么问题？

传统 AI Coding 工作方式：

```mermaid
flowchart TD
 A[人工提出需求] --> B[Agent 编写代码] --> C[人工检查结果] --> D[人工提出修改] --> E[Agent 继续修改]
 E -->|人工持续介入| C
```

Autonomous Loops 希望实现：

```mermaid
flowchart TD
 A[需求 / Spec / RFC] --> B[任务分析与规划] --> C[Agent 自主实现] --> D[代码清理与审查] --> E[自动化测试与验证] --> F{质量门禁}
 F -->|失败：错误反馈与修复| C
 F -->|通过| G[提交产物 / 下一任务]
```

人工负责目标、需求、验收标准和关键决策，Agent 负责执行、验证、修复和持续迭代。**从人工驱动 Agent，转向工程机制驱动 Agent。**

## 二、六种 Agent Loop 架构

架构复杂度示意（主观示意，非实测数据）：

```mermaid
xychart-beta
 title "架构复杂度示意"
 x-axis [Sequential, NanoClaw, Infinite, PR-Loop, De-Sloppify, RFC-DAG]
 y-axis "相对复杂度" 0 --> 100
 bar [18,25,49,67,28,100]
```

### 1. Sequential Pipeline：顺序流水线

最简单，也最容易落地的一种模式。将复杂任务拆解成多个独立的 Agent 调用，由 Shell 或 Python 控制执行顺序。

```mermaid
flowchart TD
 A[Implement：实现需求 / TDD] --> B[Cleanup：清理冗余代码和测试] --> C[Verify：构建、测试、静态检查] --> D[Commit：提交最终产物]
```

各阶段采用独立上下文。例如应用到 Python 接口自动化项目：

```bash
#!/bin/bash
set -e
claude -p "读取需求，生成接口自动化测试用例"
claude -p "审查测试代码，清理重复逻辑和无效断言"
pytest tests/ --alluredir=allure-results
claude -p "根据测试结果生成测试报告"
```

这种架构不需要复杂的 Agent 框架。Shell 本身就是最基础的 Harness。还可以进一步扩展模型分级路由、工具权限隔离、文件形式的上下文传递、阶段失败中断、执行日志记录。适合日常开发、自动化测试、环境巡检、代码审查等固定流程。

### 2. NanoClaw REPL：持久化交互循环

主要解决 Agent 会话连续性的问题。

```mermaid
flowchart TD
 A[用户输入] --> B[Session Manager：读取 / 更新历史]
 B <-->|持久化会话状态| C[Markdown 文件]
 B --> D[Agent 执行与响应] --> A
```

ECC 使用 Markdown 作为会话存储介质。这种方式简单、透明、可人工编辑，不需要额外部署数据库。缺点是历史对话不断累积，会导致上下文膨胀和 Token 消耗增加。它更适合交互式 CLI，而不是大规模无人值守任务。

### 3. Infinite Agentic Loop：并行生成循环

由一个主 Agent 负责规划和分配任务，多个子 Agent 同时生成不同的产物。

```mermaid
flowchart TD
 S[Spec 需求规范] --> O[Orchestrator：规划、编号、分配任务]
 O --> A[Agent A：独立任务方向] --> X[产物 1]
 O --> B[Agent B：独立任务方向] --> Y[产物 2]
 O --> C[Agent C：独立任务方向] --> Z[产物 3]
 X & Y & Z --> H[汇总并进入下一批次]
 H --> O
```

以测试场景为例：

| 子 Agent | 独立职责 |
|---|---|
| Agent A | 正常业务流程测试 |
| Agent B | 异常业务流程测试 |
| Agent C | 边界值测试 |
| Agent D | 安全及权限测试 |
| Agent E | 并发及幂等性测试 |

关键不是多开几个 Agent，而是**任务分配阶段就明确各个 Agent 的职责和产物边界**，避免重复劳动。适合测试用例扩展、评测数据集构造、多方案生成、批量需求分析等场景。

### 4. Continuous Claude PR Loop：持续开发循环

将 Agent 与 Git、PR、CI/CD 结合，形成长期运行的自动化研发流程。

```mermaid
flowchart TD
 A[创建独立分支] --> B[Agent 实现任务] --> C[独立 Review] --> D[提交代码并创建 PR] --> E[执行 CI / 自动化测试] --> F{CI 通过？}
 F -->|否| G[分析日志并修复] --> E
 F -->|是| H[Merge PR] --> I[更新进度 / 下一轮] --> A
```

**跨轮次状态传递**：每轮 Agent 结束后，将已经完成的任务、未完成的任务、错误原因、后续计划写入共享文件，例如 `SHARED_TASK_NOTES.md`。下一轮不必重新读取全部聊天历史。

**执行预算控制**：

| 参数 | 作用 |
|---|---|
| `--max-runs` | 限制执行轮次 |
| `--max-cost` | 限制费用 |
| `--max-duration` | 限制运行时间 |
| `--ci-retry-max` | 限制 CI 修复次数 |
| `--completion-signal` | 定义完成信号 |

这已经具备一个基础 Agent Harness 的主要特征。

### 5. De-Sloppify：AI 代码去冗余机制

AI 编码经常出现以下问题：

- 大量没有实际价值的测试用例。
- 重复封装、过度抽象。
- 不必要的异常处理。
- 为未来可能出现的需求提前设计复杂架构。
- 废弃代码、无用日志、重复文档。
- 测试通过了，却没有真正验证业务逻辑。

与其在一个 Prompt 中不断增加限制，不如将实现和清理拆成两个阶段。

```mermaid
flowchart TD
 subgraph Traditional[传统方式]
 A[一个 Agent：实现 + 测试 + 审查 + 重构] --> B[职责混杂，容易延续自己的错误判断]
 end
 subgraph Clean[De-Sloppify]
 C[Agent A：实现] --> D[Agent B：清理] --> E[确定性测试验证]
 end
```

两个 Agent 可以使用同一个模型，重点在于独立的任务目标和上下文。不过，清理阶段也可能误删必要的防御逻辑和边界测试，因此必须配合回归验证，而不能仅凭模型判断。

### 6. Ralphinho：RFC 驱动的 DAG 多智能体编排

六种模式中最复杂的一种。先通过 RFC 或 PRD 进行任务拆解，再生成 DAG（有向无环图），根据真实的任务依赖关系决定串行和并行顺序。

```mermaid
flowchart TD
 R[RFC / PRD] --> P[任务拆解与依赖分析]
 P --> A[Layer 0：Unit A] & B[Layer 0：Unit B]
 A & B --> C[Layer 1：Unit C]
 C --> D[Layer 2：Unit D] & E[Layer 2：Unit E]
 D & E --> M[Merge Queue / 最终验证]
```

同层任务可并行执行，存在依赖的任务按层推进。每个任务单元包含任务 ID、需求描述、依赖关系、验收条件和复杂度等级。复杂度不同，执行流程也不同。

| 复杂度 | 执行流程 |
|---|---|
| Trivial | 实现 → 测试 |
| Small | 实现 → 测试 → 审查 |
| Medium | 研究 → 规划 → 实现 → 测试 → 审查 → 修复 |
| Large | 完整流程 + 最终独立审查 |

这是一种动态 Harness 设计思想：不是所有任务都需要经过完整的 Agent 工作流。同时还需要解决工作区隔离、合并冲突、失败恢复和状态持久化问题。前文记录的参考架构使用独立 worktree 和 SQLite 状态存储。

以上六种架构为前文对原 Skill 的解读，流程图和测试场景示例是结合其思想重新整理的。

## 三、提炼出的 Agent Harness 工程规范

如果抛开 Claude Code 本身，这份 Skill 可以抽象出以下通用工程能力。

| 工程能力 | 解决的问题 |
|---|---|
| Task Decomposition | 复杂任务如何拆解 |
| Orchestration | 任务如何串行、并行执行 |
| Context Isolation | 如何避免上下文污染 |
| Context Persistence | 如何跨轮次传递状态 |
| Model Routing | 如何平衡模型能力和成本 |
| Quality Gate | 如何判断产物是否合格 |
| Verification Loop | 如何形成验证闭环 |
| Failure Recovery | 如何避免无效重复重试 |
| Budget Control | 如何控制 Token、时间和费用 |
| Stop Condition | 如何判断任务真正完成 |
| Workspace Isolation | 如何避免并行修改冲突 |
| Human-in-the-loop | 如何保留人工决策权 |

通用架构：

```mermaid
flowchart TD
 U[Human / User：目标、规范、验收标准] --> O
 subgraph H[Agent Harness]
 O[Orchestrator / Scheduler] --> P[任务规划] & S[状态管理] & B[预算控制] & M[模型路由]
 P & S & B & M --> A
 subgraph L[Agent Execution Loop]
 A[Plan] --> C[Act] --> V[Observe] --> R[Reflect] --> A
 end
 R --> Q[Quality Gate] & T[Eval / Test] & F[Recovery]
 Q & T & F --> E[Artifacts · Logs · Memory · Checkpoints]
 end
 E --> Z[可验证、可追溯的最终产物]
```

| 概念 | 职责 |
|---|---|
| Agent Loop | 单个 Agent 如何思考、调用工具、观察结果并继续行动 |
| Agent Workflow | 多个任务、阶段和 Agent 如何协同完成目标 |
| Agent Harness | 如何约束、管理、验证、恢复整个执行过程 |

Autonomous Loops 实际上跨越了这三个层次。

## 四、如何选择合适的 Loop？

根据实际业务场景选择，不必盲目追求复杂架构。以下将原交互式架构选择器转换为完整静态决策表，复杂度为主观示意。

| 业务场景 | 推荐架构 | 建议 | 复杂度 |
|---|---|---|---|
| 固定流程、日常自动化任务 | Sequential Pipeline | 采用确定性流水线，必要阶段调用 LLM | 1/5 |
| 持续对话、CLI 交互 | NanoClaw REPL | 优先解决会话持久化和上下文管理 | 2/5 |
| 批量生成测试用例或评测数据 | Infinite Agentic Loop | 明确分配子任务，限制并行数和生成预算 | 3/5 |
| 持续开发、自动修复、CI/CD | Continuous PR Loop | 使用 CI 作为质量门禁，限制重试和运行时间 | 4/5 |
| 项目冗余、代码质量差 | De-Sloppify | 增加独立清理阶段，再执行完整回归测试 | 2/5 |
| 大型需求、多模块依赖开发 | RFC-Driven DAG | 引入任务依赖图、独立工作区和合并队列 | 5/5 |

## 五、结合 QAT 和 API 自动化框架

结合 QAT、auto-api-test-harness，以及「大道至简」「不重复造 Agent Runtime」「真正跑起来、用起来」的原则，这份 Skill 有不少可以直接借鉴的地方。但不建议将六种模式全部实现一遍。

### 5.1 QAT：做测试领域工作流，而不是重新造 Agent Loop

```mermaid
flowchart TD
 Q[QAT CLI] --> D
 subgraph D[QAT Domain Layer]
 A[需求分析] --- B[测试设计] --- C[接口自动化]
 E[测试报告] --- F[质量门禁] --- G[失败恢复]
 end
 D --> P[Pi Runtime：Agent Loop · Session · Tools · TUI]
 P --> L[LLM] & S[Filesystem] & T[Test Tools]
```

QAT 负责测试专业领域的流程规范、验收条件和产物管理，底层 Agent Loop 继续交给原生 Pi。

| 优先级 | 能力 | 实现形式 |
|---|---|---|
| P0 | Sequential Pipeline | 固定测试工作流 |
| P0 | Quality Gate | 确定性质量校验 |
| P0 | Context Persistence | Markdown / JSON |
| P0 | Stop Condition | 明确退出条件 |
| P1 | De-Sloppify | 独立测试资产审查 |
| P1 | Failure Recovery | 失败分类及有限重试 |
| P2 | Parallel Agents | 按需并行生成 |
| P3 | RFC-DAG | 大型复杂任务编排 |

### 5.2 auto-api-test-harness：确定性执行 + AI 自检循环

```mermaid
flowchart TD
 A[用户输入测试目标] --> B[Agent 识别意图与规划场景] --> C[匹配 API / Workflow] --> D[确认参数与依赖关系] --> E[Python / Pytest 确定性执行] --> F{测试通过？}
 F -->|否| G[AI 失败归因 / 有限修复重试] --> E
 F -->|是| H[生成报告与执行证据] --> I[用例与经验沉淀]
```

核心原则是：**AI 负责不确定性的决策，代码负责确定性的执行。**

例如一个 50 个 API 串联的业务流程，不应该让 Agent 每次都重新推理 50 个节点的执行顺序。可以由 AI 首次完成编排，保存为结构化 Workflow，后续直接使用 Python 执行。只有遇到异常或需要扩展场景时，才重新调用模型。

### 5.3 将失败自检机制进一步工程化

这是基于原文提出的扩展设计，并非 ECC 已经实现的全部功能。

| 失败类型 | 处理策略 |
|---|---|
| 网络异常 | 程序有限重试 |
| Token 过期 | 调用认证刷新机制 |
| 参数缺失 | 检查 Schema，补充或人工确认 |
| 上下游依赖错误 | 检查变量映射 |
| 测试脚本错误 | AI 分析并提出修复 |
| 业务断言失败 | 保留失败证据，分析潜在缺陷 |
| 环境异常 | 中断任务，输出巡检结果 |
| 未知异常 | AI 诊断，必要时人工介入 |

特别注意：**测试失败不等于测试脚本需要修复。** 不能为了让测试通过，就让 Agent 修改业务断言、降低验收标准或者忽略真实缺陷。这一点在测试领域比 Coding Agent 更加重要。

## 六、Agent Loop 最容易踩的坑

结合原文的反模式，实际工程中应该重点防范以下问题。

| 反模式 | 正确做法 |
|---|---|
| 无限执行 | 设置轮次、费用、时间预算 |
| 重复失败、重复重试 | 错误分类、根因分析 |
| 每轮重新读取所有历史 | 结构化状态与增量上下文 |
| Agent 自己实现、自己验收 | 独立审查与确定性验证 |
| 所有任务都调用大模型 | 按复杂度路由 |
| 所有任务都使用多 Agent | 简单任务直接执行 |
| 并行修改同一个文件 | 工作区隔离与合并控制 |
| Agent 声称完成就算完成 | 客观验收条件 |
| 为了测试通过修改断言 | 保护原始验收标准 |
| 不断增加框架能力 | 以真实业务闭环验证价值 |

## 七、最值得沉淀的目录结构

如果将这些思想提炼成一个独立、可复用的 Agent Loop Skill，建议设计成下面这样，而不是将其实现为一个庞大的框架。

```text
agent-loop/
├── SKILL.md
├── references/
│   ├── sequential-pipeline.md
│   ├── parallel-execution.md
│   ├── context-persistence.md
│   ├── quality-gate.md
│   ├── failure-recovery.md
│   ├── de-sloppify.md
│   └── rfc-dag.md
├── templates/
│   ├── task.yaml
│   ├── workflow.yaml
│   ├── checkpoint.json
│   ├── acceptance.yaml
│   └── progress.md
└── scripts/
    ├── run_pipeline.py
    ├── verify.py
    └── recover.py
```

其中 Skill 定义方法论和执行规范，脚本负责确定性操作，模板负责标准化输入输出。不绑定特定模型，也不绑定特定 Agent Runtime，可以按需适配 Codex CLI、Claude Code、Pi 或其他 Agent 工具。

## 八、新版 Skill 有什么变化？

替代版本：[continuous-agent-loop/SKILL.md](https://github.com/affaan-m/ECC/blob/main/skills/continuous-agent-loop/SKILL.md)

前文记录新版只有 44 行，更倾向于作为一个工作流路由入口，将任务分解、代码质量、评测和会话持久化交给其他专业 Skill。

| Skill | 职责 |
|---|---|
| `ralphinho-rfc-pipeline` | 需求拆解与任务编排 |
| `plankton-code-quality` | 代码质量控制 |
| `eval-harness` | 自动化评测 |
| `nanoclaw-repl` | 会话持久化 |

新版还强调，当循环出现停滞时，应当冻结执行、审查 Harness、缩小失败任务范围，再基于明确的验收标准重新执行。这种变化也体现了模块化 Skill 设计的思路：一个 Skill 不必承担所有职责。

## 九、总结

这份 Skill 的价值不在于教你如何实现一个无限循环的 Agent，而在于教你如何设计一个**知道什么时候继续、什么时候修复、什么时候停止的 Agent 系统**。

最值得吸收的五个思想：

- **Fresh Context**：独立上下文，降低长会话污染。
- **De-Sloppify**：实现与清理分离，治理 AI 生成的冗余产物。
- **Quality Gate**：以客观执行结果作为质量依据。
- **State Persistence**：通过外部状态实现跨轮次执行和恢复。
- **Adaptive Workflow**：根据任务复杂度选择不同的工作流。

对于目前的项目，建议先采用这个最小组合：

```mermaid
flowchart TD
 A[Sequential Pipeline · 顺序执行] --> B[De-Sloppify · 独立清理] --> C[Quality Gate · 质量门禁] --> D[Failure Recovery · 失败恢复] --> E[State Persistence · 状态持久化] --> F[Minimal Agent Harness：最小可用的智能体执行治理体系]
```

没有必要一开始就引入多 Agent 调度中心、DAG 引擎、复杂的记忆系统和自研 Runtime。先让一个真实的业务流程稳定运行，再根据实际瓶颈增加能力。

**Agent Engineering 的核心，不是让 Agent 做得越来越多，而是让 Agent 做的每一件事越来越可靠。**

说明：本文基于前文对原始 Skill 和新版替代 Skill 的解读整理，未实际安装、运行其中的参考项目，也没有审查当前本地项目源码。QAT 架构映射、测试自检机制和目录设计属于扩展建议，而非原项目的实测结论。Mermaid 图表为静态重绘，未在目标阅读器中实际渲染验证。

---

## 推荐标签

#AI #AgentLoop #AgentHarness #AgentEngineering #ECC #AutonomousLoops #ContinuousAgentLoop #多智能体 #上下文工程 #质量门禁 #软件工程 #测试智能化 #自动化测试 #QAT #开源
