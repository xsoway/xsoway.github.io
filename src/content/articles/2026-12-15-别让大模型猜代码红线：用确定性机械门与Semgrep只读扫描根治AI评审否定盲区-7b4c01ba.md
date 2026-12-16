---
title: "别让大模型猜代码红线：用确定性机械门与 Semgrep 只读扫描根治 AI 评审否定盲区"
created: "2026-12-15"
tags: ["KnowledgeBase","静态分析","Semgrep","否定盲区","机械门","CodeReview"]
category: "- Alan の手札"
published: true
---

> **本篇主题：静态红线确定性拦截（Gate 1 机械门）**。不谈复杂语义推理，只解决一个核心问题——如何用 0 Token 的确定性规则与只读 Semgrep 扫描，把空 catch、SQL 拼接、合并冲突标记等“禁止项”在大模型介入前 100% 拦死。

让大模型审一份 Java 分支 Diff，提示词里明明白白写了“严禁空 catch 块吞异常、严禁 MyBatis `${}` 字符串拼接、严禁循环查库”。结果同一份代码跑三次，第一次抓出了 `${sortField}`，第二次漏了空 catch，第三次直接给出了一个干净的 `pass`。

这不是提示词写得不够长，也不是模型参数不够大。

在改造 Kora 本地 AI 知识与研发测试工作站的「分支白盒 Code Review 验收」功能时，这个问题最先暴露出来。改造前的审查链路是典型的单通管线：只读拉取分支 Diff、查本地代码图谱、检索 Wiki 业务规则，最后把所有文本打包进一次 LLM 调用里，指望模型既核对需求、又抓安全漏洞、又画影响图。跑了几轮就会发现，模型在“不要做 Y”这类硬红线上极不稳定。

---

## 一、调研复盘：为什么模型天生不适合守“否定红线”

为了搞清楚这到底是提示词问题还是架构问题，集中调研了一批 2025–2026 年的工程实践与评测文献，两个关键发现直接改变了改造思路：

1. **大模型的结构性“否定盲区”**：《AI 代码评审的三道闸门》引用 LLM-as-a-judge 综述（arXiv:2412.05579）指出，自回归模型在统计上对「不要做 Y」类约束的漏报率，明显高于「必须做 X」类。“不要在 handler 里直接查库”“不要吞异常”这类违规代码往往能跑通全部测试，换更强的模型只能缓解，无法根除。
2. **阿里云 AST 治理实战的确定性边界**：在《基于抽象语法树（AST）的代码问题修复》中，面对 1,200 多处未用变量治理，团队没有让 LLM 逐文件看，而是用 ESLint + Babel AST 精确匹配行列坐标，并对带执行副作用的 `CallExpression` 做硬拦截。规则能穷举的问题，确定性引擎的准确率是 100%，成本是 0 Token。

结论很直接：**机器能判的，绝不让模型判。** 把“禁止 Y”从写给模型看的散文，变成写给解析器看的代码规则，问题就从概率猜题变成了确定性断言。

---

## 二、选型纠结：为什么选 Semgrep OSS，放弃 SonarQube？

确定要建第一道确定性机械门（Gate 1）后，面临工具选型。Kora 的定位是单进程本地工作站，接入的代码仓既有 Java（如 `leads-task`），也有 Python 和 TypeScript，而且有一条不能破的红线：**测试阶段只读分析分支 Diff，绝不 `git checkout` 切换本地 `main` 主干工作区，绝不污染线上代码图谱。**

横向比了三个候选方案：

| 候选方案 | 语言覆盖 | 运行前置条件 | 是否适配只读分支验收 | 最终决策 |
| :--- | :--- | :--- | :--- | :--- |
| **SonarQube** | 多语言 | 需独立数据库、服务进程，Java 需全量 Maven/Gradle 编译 | 差：编译链重，且切分支编译会破坏零污染工作区 | 放弃 |
| **各语言独立 Linter 拼装** | Java(PMD/SpotBugs) + Python(Ruff) + TS(ESLint) | 每多一种语言就要维护一套运行环境与输出解析 | 一般：配置分散，Java 规则编写门槛偏高 | 暂作可选补充 |
| **内置 Diff 规则 + Semgrep OSS** | 单 CLI 覆盖 Java / Python / TS / JS / XML | 内置规则 0 依赖；Semgrep 只需单二进制 + YAML 规则 | 极佳：支持只读导出变更文件秒级扫描，无需编译 | **采用** |

Semgrep OSS（Community Edition）有一个很贴合测试团队的特点：规则用 YAML 写，语法几乎就是目标语言本身。测试开发不需要啃编译原理或写几百行 Java AST 插件，几分钟就能把团队踩过的线上坑固化成一条 0 误报的硬规则。

但还有一个现实问题：**不能要求每个拉起 Kora 的本地环境都预先装好 `semgrep`。** 如果没装就直接报错，工具就废了。因此规划了双层引擎：
- **底层（必跑，0 依赖）**：内置 Unified Diff 确定性扫描器，专盯新增行（`+`）里的最高危红线；
- **增强层（可选自动启用）**：检测到本机安装了 `semgrep` 时，只读导出目标分支变更文件跑全量 YAML 规则；未安装时平滑降级，并在报告的局限性声明里如实标注，不装作跑过了。

---

## 三、架构设计与零污染实现细节

整个 Gate 1 机械门封装在独立模块 `apps/api/app/services/review_mechanical_gate.py` 中，插在 Git Diff 采集之后、大模型审查之前：

```mermaid
flowchart TD
    IN["输入: source_dir + target_ref + changed_files + diff_text"]

    subgraph A["引擎 A: 零依赖内置 Diff 规则 (必跑)"]
        A1["逐行解析 Unified Diff 新增行 (+ 精确行号)"]
        A2["拦截: 合并冲突标记 / MyBatis ${} / SQL拼接 / 空catch / except:pass / 调试残留"]
    end

    subgraph B["引擎 B: Semgrep OSS 只读增强 (可选)"]
        B1{"shutil.which('semgrep') 且存在规则 YAML ?"}
        B2["git show target_ref:rel_path 导出变更文件到 TemporaryDirectory"]
        B3["semgrep scan --config semgrep_rules --json --quiet"]
        B4["平滑降级: 向 limitations 写入未安装 Semgrep 提示"]
    end

    MG["按 (rule_id, location) 去重合并 -> mechanical_findings"]
    HD{"存在 P0 级别违规?"}
    BLK["硬门禁: 即使 LLM 返回 pass, 强制改判 overall_verdict = block"]
    OUT["结果注入 Gate 3 Prompt (禁止忽略) + 前端表格置顶展示"]

    IN --> A1 --> A2 --> MG
    IN --> B1
    B1 -->|"是"| B2 --> B3 --> MG
    B1 -->|"否"| B4 --> MG
    MG --> HD
    HD -->|"是"| BLK --> OUT
    HD -->|"否"| OUT
```

### 1. 零污染只读扫描的关键技巧

很多工具做分支扫描会直接 `git checkout feature-branch`，这在多任务并发或本地挂着主干代码图谱的工作站里极易把工作区搞乱。

Kora 的做法是利用 `git show <target_ref>:<rel_path>`：只遍历本次 Diff 中状态非删除（`status != "D"`）的代码文件（最多前 40 个），把目标分支的文件字节流直接写进 Python `tempfile.TemporaryDirectory()`，再把临时目录路径交给 `semgrep scan --json --quiet`。扫描结束临时目录自动销毁，本地仓库从头到尾一个字节都不动。

### 2. 内置规则与 Semgrep 基线规则怎么配

内置规则不依赖任何外部二进制，直接扫描 Diff 的 `+` 新增行，精确算出新文件行号 `file:line`，覆盖 6 条高频硬红线：
- **P0 阻塞**：Git 合并冲突标记（`<<<<<<< / ======= / >>>>>>>`）、MyBatis XML 中的 `${...}` 非参数化直拼、Java `executeQuery/executeUpdate(... + ...)` SQL 拼接；
- **P1 高危**：Java/JS 单行空 `catch (...) {}`、Python `except ...: pass` 静默吞异常；
- **P2 提示**：非测试代码中残留 `System.out.println` / `printStackTrace` / `debugger`。

对于跨行结构模式（比如跨行空 `catch`、`for` 循环内调用 Mapper/Dao 造成 N+1 查询、`subprocess(..., shell=True)` 命令注入、前端 `dangerouslySetInnerHTML` XSS），落盘在 `workspace/system/semgrep_rules/kora-baseline.yml`：

```yaml
rules:
  - id: kora-java-db-call-in-loop
    languages: [java]
    severity: WARNING
    message: "循环内调用 Mapper/Repository/Dao 查询（疑似 N+1 性能隐患），请核实是否可改为批量查询"
    patterns:
      - pattern-inside: |
          for (...) {
            ...
          }
      - pattern-regex: "\\b\\w+(Mapper|Repository|Dao)\\.(select|find|get|query)\\w*\\("
```

团队以后每复盘出一个典型线上坑，只要往 `workspace/system/semgrep_rules/` 目录扔一条 YAML 规则，无需改动一行后端代码就能立刻生效。

### 3. 硬门禁与上下文联动

机械门跑完不是孤立展示就算了，还做了两处关键联动：
1. **强制拦截**：在 `branch_review_service.py` 汇总结论时，只要 `mechanical_findings` 里有一条 `P0`，哪怕大模型在后续审查里乐观给出了 `overall_verdict = "pass"`，后端也会硬性改判为 `"block"`。
2. **喂给大模型减负**：把机械门已经抓出的 `mechanical_findings` 格式化后放进 LLM 的 `user_prompt`，明确告知模型“这些违规已由确定性规则检出，禁止忽略，也无需重复猜测基础语法红线”，把模型的注意力彻底省下来看复杂业务逻辑。

---

## 四、解决的问题、验证状态与当前边界

### 解决了什么
- **根治否定盲区**：空 catch、MyBatis `${}`、SQL 拼接、冲突标记等确定性违规从“看模型心情”变成 100% 稳定检出；
- **压缩无效 Token**：不再靠反复加长提示词去叮嘱基础编码规范；
- **保护主干工作区**：`git show` 临时目录导出机制让 Semgrep 也能做到完全只读、零污染。

### 当前验证状态与边界限制
- **已通过验证**：在 `apps/api/tests/test_branch_review_phase2.py` 中已完成单元测试验证（覆盖 MyBatis `${}`、空 catch、Python `except: pass`、调试残留精准行号定位，以及 Mock LLM 返回 `pass` 时被 Gate 1 P0 强制改判为 `block`）。
- **边界与待验证项**：
  - 目前内置规则仅扫描 Diff 新增行，不解析跨文件数据流（例如变量在 A 文件拼接、B 文件执行 SQL）；这类复杂污点追踪仍依赖 Semgrep 规则或 Gate 3 语义评审；
  - Semgrep OSS 在本机未安装时会平滑降级，真实多语言大仓上的规则误报率还需要在后续实际业务分支上持续校准。

---

## 五、给测试/研发团队的落地思路

如果你的团队也在落地 AI Code Review，可以按这四步低成本抄思路：
1. **先把近半年复盘过的 10 个线上低级 Bug 列出来**，筛出所有“禁止做 Y”的规则（吞异常、SQL 直拼、循环查库、硬编码开关），从 Prompt 里删掉，写成 10 条 Semgrep YAML；
2. **在 CI 或本地脚本里只扫本次 Diff 变更文件**，不要一上来扫全仓历史债务，否则上千条旧告警会直接把门禁打废；
3. **机械门发现直接与合入/验收结论绑定**，P0 机械红线一票否决，不给大模型“打圆场”的机会；
4. **未装工具时诚实降级并写入局限性声明**，绝不让团队以为“没报错就是检查通过了”。

---

**推荐标签**：`#AI代码审查` `#Semgrep` `#静态分析` `#测试开发` `#质量工程` `#CodeReview`
