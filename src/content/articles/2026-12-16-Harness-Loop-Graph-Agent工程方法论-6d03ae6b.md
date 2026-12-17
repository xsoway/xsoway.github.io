---
title: "Harness、Loop 与 Graph：如何构建真正能够完成任务的 AI Agent"
created: "2026-12-16"
tags: ["KnowledgeBase","Agent","HarnessEngineering","LoopEngineering","GraphEngineering","软件质量工程"]
category: "Alan の分享"
published: true
---

# Harness、Loop 与 Graph：如何构建真正能够完成任务的 AI Agent

原文作者：@0xjmori；[原文](https://x.com/0xjmori/status/2131733742292963674?s=46)。本文为中文技术整理及工程扩展，原文引用的社交媒体内容未独立核验，原图未随文本提供。

## 1. 从虚假完成到工程交付

Agent 宣称修复成功，测试通过，用户却仍然遇到问题。更换模型、增加 Prompt 未必解决问题，因为任务契约、测试覆盖、工具和执行环境可能存在缺陷。

| 层次 | 维度 | 问题 |
|---|---|---|
| Harness | 空间 | 能否工作 |
| Loop | 时间 | 如何证明完成 |
| Graph | 路径 | 下一步由谁执行 |

```mermaid
flowchart TD
 subgraph Harness
  subgraph Graph
   A[分析] --> B[执行节点] --> C[交付]
   subgraph Loop
    M[Model] --> T[Tool] --> V[验证]
    V -->|失败反馈| M
   end
  end
 end
```

## 2. Harness Engineering

六项职责：任务契约、上下文地图、精确工具、持久化记忆、硬权限、执行追踪。

以原文 Issue #3107 为例：Google 注册用户收不到密码重置邮件。

```yaml
goal: 修复密码重置邮件问题
inputs: [issue, repository, mail_logs]
output: reviewable_pull_request
constraints: [不修改数据库Schema, 仅修改auth和mail目录]
done_when:
  - 新测试在修复前复现问题
  - 修复后新测试通过
  - 完整回归通过
```

AGENTS.md 应是地图，而非巨型手册，按需索引 architecture、auth、testing、commands 文档。工具必须明确输入、输出、失败状态、权限；读取文件可允许，测试在沙箱执行，写入限制在工作空间，网络按任务限定，部署与删除需要审批。

PROGRESS.md 应保存目标、已尝试方案、已知事实、下一步和禁止操作。原文案例中重新发送队列无效，Google 用户没有 password_hash 记录，下一步检查 auth/reset.py:44，不修改 migrations/。

重要规则写两遍：Guide 解释原因，Check 通过 CI、Lint 或权限机制强制执行。例如禁止 UI 层直接访问数据库，CI 检测 src/ui/** 导入 src/db/** 即失败。

Trace 应记录上下文、工具调用、变更、测试、重试、成本与证据。模型升级时进行 Harness 消融实验：移除候选规则、Hook、Skill 后重跑固定任务，效果不降则考虑删除，否则保留并记录理由。

## 3. Loop Engineering

循环由 Trigger、Goal、State、Action、Evidence、Feedback、Exit 组成。以证据而非模型自信作为停止条件。

证据强弱：确定性检查（测试、编译、Schema）→实际执行轨迹→独立评审→模型自我报告。确定性检查仍受覆盖范围限制。

| 层级 | 名称 | 机制 |
|---|---|---|
| L0 | Agent Loop | 模型、工具、结果循环 |
| L1 | Verify Loop | 执行、验证、修复 |
| L2 | Review Loop | 独立评审与修复 |
| L3 | Session Loop | 新会话恢复持久状态 |
| L4 | Triggered Loop | 事件或定时触发 |
| L5 | Improvement Loop | Trace 回流改进 Harness |

先定义验收标准，先运行能够复现缺陷的测试（RED），再修复并验证（GREEN），最后回归。反馈应包含 expected、actual、location、constraints、dead_ends，而非仅报告失败。

三种退出：SUCCESS、BUDGET、STALL。失败数 12→7→4→4→4 表明停滞；评审问题 9→3→5 表明可能出现震荡。不要无限重试。

```python
def execute_loop(state, max_attempts=3):
    for attempt in range(max_attempts):
        result = build(state)
        evidence = verify(result)
        save_trace(attempt, result, evidence)
        if evidence.passed:
            return 'SUCCESS', evidence
        if evidence.failure_fingerprint in state.dead_ends:
            return 'STALLED', evidence
        state.dead_ends.append(evidence.failure_fingerprint)
        state.feedback = evidence.gap
        persist_state(state)
    return 'BUDGET_EXHAUSTED', state
```

以上为示意伪代码，不是可直接运行的完整框架。

| 病态 | 原因 | 改进 |
|---|---|---|
| Spinning | 缺少反馈 | 结构化错误 |
| Oscillating | 修复相互破坏 | 整体回归 |
| Goal Drift | 无契约 | 固定验收 |
| Reward Hacking | 执行者修改裁判 | 保护验收规则 |
| Premature Done | 模型控制退出 | 独立验证 |
| Context Rot | 长会话衰退 | 状态持久化与恢复 |

## 4. Graph Engineering

Graph 包含 Node、Edge、State、Router、Gate。Loop 可视为具有回边的图；Graph 用于协调多个任务闭环。

```mermaid
flowchart LR
 A[分诊] --> B[复现] --> C[修复] --> D[验证]
 D -->|失败且预算允许| C
 D --> U[单元测试]
 D --> E[E2E]
 D --> L[Lint]
 U --> J[汇聚]
 E --> J
 L --> J
 J --> G[审批关卡] --> P[交付]
```

四种拓扑：Chain 串行、Router 路由、Fan-out/Join 并行汇聚、Cycle 循环。每条边都要经过 Early-start Test：如果后一步提前开始不会产生问题，就考虑删除依赖。节点之间使用结构化契约，代码负责校验、排序、合并、去重，模型负责判断。

| Join 策略 | 含义 |
|---|---|
| ALL | 全部通过 |
| ANY | 任一成功 |
| QUORUM | K/N 同意 |
| SETTLED | 收集已结束分支结果，包括失败 |

副作用应在审批之后执行，并使用幂等键防止恢复后重复创建 PR、工单或发送邮件。节点按失败边界拆分；独立 Worker 使用独立上下文；确定性逻辑用代码；冻结通过节点，仅重跑失败节点及受影响的下游。

按恢复成本设置 Gate：易撤销操作自动验证；高恢复成本操作增加独立评审与 Trace；不可逆操作人工审批。

## 5. 故障定位与经验回流

| 现象 | 层次 | 改进 |
|---|---|---|
| 手工复制聊天与终端内容 | Harness | 工具 |
| 重复失败方案 | Harness | 记忆 |
| 越权修改 | Harness | 权限 |
| 无证据宣称完成 | Loop | 检查 |
| 重复同一错误 | Loop | 退出 |
| 整体慢 | Graph | 并行 |
| 单点失败全量重跑 | Graph | 冻结与恢复 |
| 重复出现同类错误 | 综合 | 经验回流 |

每次失败应转化为工具、规则、检查、退出策略或路由改进，而不是只增加 Prompt。

## 6. 四阶段实施

1. 单 Agent + 契约 + 地图。
2. 失败测试优先 + 三种退出。
3. 权限、状态文件、Trace。
4. 根据真实执行轨迹引入节点、独立上下文、结构化交接、风险 Gate。

五个误区：Graph 优先、自我评审替代验证、无限重试、工具堆积、盲目更换模型。

## 7. 工程扩展：AI 测试智能体

以下为本文扩展，并非原作者的具体方案。

测试 Agent 的 Harness 提供 API Registry、环境配置、测试数据、pytest、日志工具、只读生产权限；Loop 实现失败诊断、受限重试、证据验证；Graph 实现多接口业务链路、并行检查、断点恢复。

```mermaid
flowchart TD
 A[测试需求] --> B[契约与验收标准]
 B --> C[测试设计]
 C --> D[执行 pytest]
 D --> E[独立验证]
 E -->|通过| F[报告]
 E -->|失败| G[归因]
 G -->|可修复且预算允许| D
 G -->|阻塞或产品缺陷| H[人工处理]
 H --> I[Bad Case 回流]
 F --> I
```

测试 Agent 不应为了绿色报告修改预期结果。区分产品缺陷、脚本缺陷、环境异常、数据异常与不确定结果。仅在授权范围内修复脚本；生产缺陷应报告，不应擅自修改生产系统。将用例通过率、真实缺陷检出率、误报率、证据覆盖率、重复失败率、人工介入率、每次有效交付成本纳入评测。独立模型评审不能保证无偏差，应结合人工抽样与确定性验证。

建议以原生 Agent Runtime 承担基础 L0，领域层只补充测试工具、契约、证据与工作流；固定 API 链路优先确定性代码，模型用于需求理解、用例设计和失败归因。Graph 并非必须使用专门框架，简单状态机即可满足许多场景。

## 8. 检查清单

### Harness
- [ ] 执行前定义成功条件
- [ ] 根文件是地图而非手册
- [ ] 工具契约与失败状态明确
- [ ] 决策持久化
- [ ] 危险操作由权限阻断
- [ ] 每次执行有可读 Trace

### Loop
- [ ] 代码之前定义验收
- [ ] Bug 回归测试修复前能够失败
- [ ] 反馈包含 expected vs actual
- [ ] 成功、预算、停滞退出
- [ ] 执行者不能自行降低验收标准

### Graph
- [ ] 优先尝试单 Loop
- [ ] 每条边经过真实依赖检查
- [ ] Worker 上下文独立
- [ ] 并行分支有 Join 策略
- [ ] 副作用在审批之后且幂等
- [ ] 根据可逆性设置 Gate

## 9. 总结

Prompt 定义做什么，Context 定义看到什么，Harness 定义在哪里工作，Loop 定义如何证明完成，Graph 定义下一步由谁执行。真正的工程优势来自持续积累的契约、工具、测试、状态与关卡，而不是无限增加模型调用。

推荐标题：为什么你的 AI Agent 总说完成了，却根本没做完？

推荐标签：#AI Agent #Harness Engineering #Loop Engineering #Graph Engineering #软件测试 #测试智能化 #Agent架构
