---
title: "codebase-graph-prd-rules v1.1.0：把源码梳理成可机械校验的业务规则文档"
created: "2026-12-08"
tags: ["- KnowledgeBase"]
category: "- Alan の开源"
published: true
---

# codebase-graph-prd-rules v1.1.0：把源码梳理成可机械校验的业务规则文档

在真实研发团队里，有一个反复出现的痛点：**老项目没有 PRD，或者 PRD 早就和线上代码脱节；真正决定业务行为的规则，散落在注解、动态 SQL、数据库唯一索引、配置默认值和研发的口口相传里。**

直接让大模型“读代码写文档”往往会踩四个坑：
1. **只看主流程 `if/else`**，漏掉事务回滚、分布式锁、MyBatis 动态 SQL 退化、配置兜底值等暗逻辑；
2. **行号幻觉与长文档偷懒**，引用不存在的文件/行号，或在文档后半段写“其余省略 / 同上 / TODO”；
3. **把图谱推断或过时注释当事实**，混淆“代码实际执行的规则”和“注释以为的规则”；
4. **每次小迭代都要全量重扫**，大项目输出超长、难以维护，也没有规则到测试用例的追溯闭环。

`codebase-graph-prd-rules` 就是为了解决这些问题而构建的开源 AI Agent Skill 套件。本次 **v1.1.0** 围绕**精准度、全面性、检查机制、输出契约与工程闭环**完成了一次系统性升级。

## 一、项目简介：两个互补的源码级规则提取 Skill

`codebase-graph-prd-rules` 包含两个零第三方依赖（Python 3.9+ 标准库）、自包含的 AI Agent Skill，核心理念是：**图谱导航、暗逻辑排查、源码确认、机械门禁、只读安全**。

两者覆盖不同粒度，并通过统一的 `<MOD>` 模块简称、`BR-<MOD>-NNN` / `TC-<MOD>-NNN` 编号体系以及共享的 `graphify-out/graph.json` 无缝衔接：

| 维度 | `codebase-graph-business-rules` | `codebase-graph-module-rules` |
|---|---|---|
| **适用范围** | 全项目业务规则梳理（`>8` 模块自动分章落盘） | 单个明确边界的业务模块 / 复杂规则深挖 |
| **典型输入** | 项目根目录 + 源码范围（或 `git diff` 区间） | 功能描述 / 模块名 / 入口线索（或 `git diff`） |
| **核心产出** | 模块地图、实体/状态、数据与配置、逐模块规则、暗逻辑审计、测试范围、可选 CSV/JSON 账本、变更影响单 | 边界与关系图、三层规则、8 列排序细则（含空值/并列键）、状态迁移矩阵、P0/P1 测试矩阵、变更影响单 |
| **跨 Skill 交接** | 定义全局 `<MOD>` 编码并生成 `graphify-out/graph.json` | 复用已有 `<MOD>`、`BR-<MOD>-NNN` 与共享图谱 |
| **触发场景** | “梳理全项目 / 建立 PRD 基线 / 规则增量刷新” | “深挖某个模块 / 排查排序规则 / 模块规则变更” |

## 二、核心设计哲学

### 1. 三层规则解耦，拒绝把一切混称“优先级”

所有业务规则强制拆分为三层，避免产品、研发和 QA 在口径上鸡同鸭讲：

- **资格过滤层**：候选对象能否进入业务链路（前置校验、状态门槛、黑白名单）。
- **候选排序层**：谁先被处理——强制落盘 **8 列排序细则**（顺序字段、排序方向、null/空值处理、并列键 Tie-breaker、来源比较器/SQL、后置过滤、终止条件与备注），以实际代码比较器或 SQL `ORDER BY` 为准。
- **运行时控制层**：限额、去重、分布式锁、并发竞争、下游调用与失败回滚。

### 2. 严格的证据分级模型

为了杜绝“静态分析冒充运行结论”或“推断边冒充真实调用”，输出必须严格按证据等级分层表述：

| 证据等级 | 允许写出的结论 | 严禁写出的结论 |
|---|---|---|
| **源码 / SQL / 配置已复核** | 当前实现的条件、顺序、字段、调用与副作用 | 外部系统的最终线上执行结果 |
| **图谱 `EXTRACTED`** | 定位线索与静态结构关系 | 未读具体实现的业务合同 |
| **图谱 `INFERRED`** | 仅标注为“待源码确认”的候选关系 | 已确认调用或业务规则 |
| **注释 / 日志 / 字段名** | 补充设计意图或标注为待确认项 | 独立于代码的事实依据 |
| **实际运行观测** | 该特定环境与输入下的观测结果 | 未覆盖场景的普遍保证 |

### 3. 默认只读的安全边界

两个 Skill 均严格限定为**只分析、写文档**：未经显式授权，绝不调用真实下游服务、发送真实数据、修改数据库或执行生产动作，并对未执行的验证项如实声明；同时在包校验与文档门禁中内置统一正则，阻断 API Key、Token、私钥及本机绝对路径（`[本机路径已隐藏]`、`/home/...`）泄露。

## 三、v1.1.0 核心工程化升级详解

v1.1.0 将这套 Skill 真正推进到了“像生产软件一样交付与验收”的阶段，核心执行流升级为 **5 阶段 SOP**：

```mermaid
flowchart TD
  P1["Phase 1: 摸底与模式判定\n事实/缺口声明 · 全量或 Diff"] --> P2["Phase 2: 图谱建图与定位\nGraphify 优先 · 多语言静态降级"]
  P2 --> P3["Phase 3: 暗逻辑与源码审计\n6 类清单排查 · 冲突显式打标"]
  P3 --> P4["Phase 4: 契约化落盘\n强制 Schema · >8模块分章 · 账本"]
  P4 --> P5["Phase 5: 机械质量门禁\nverify_rules_doc.py 校验闭环"]
```

### 1. 产出文档自动化质量门禁（`verify_rules_doc.py` / `verify-rules-doc`）

这是 v1.1.0 最关键的工程升级。过去只校验 Skill 包本身是否合规，无法约束模型最终写出的 Markdown 质量。现在两个 Skill 均内置了独立的零依赖门禁脚本 `scripts/verify_rules_doc.py`（同时在 `pyproject.toml` 注册为全局命令 `verify-rules-doc`），在交付前对产出文档执行 **7 项机械校验**：

1. **源码行号真实性核验**：正则提取文档中所有 `path/to/file.ext:line` 与 `:start-end` 引用，结合 `--repo` 核查目标文件是否真实存在、路径是否越出仓库根、行号是否超出文件实际总行数，彻底拦截行号幻觉。
2. **模式化必填章节校验**：按 `--mode business` 或 `--mode module` 校验核心章节是否齐全（范围与证据边界、系统/模块地图或模块定义、业务规则表、测试矩阵、待确认项、代码追溯/验证记录）。
3. **Mermaid 语法与围栏闭合检查**：检查所有代码块围栏是否配对闭合，校验每个 `mermaid` 代码块非空且首行声明合法图表类型（`flowchart`、`sequenceDiagram`、`stateDiagram-v2`、`erDiagram` 等）。
4. **反偷懒 / 占位符扫描**：在非代码块区域扫描 `TODO`、`TBD`、`FIXME`、`XXX`、`其余省略`、`此处略`、`以下略`、`同上`、`待补充`、`略去不表` 等偷懒标记，发现即报错。
5. **规则与测试双向追溯覆盖率**：自动解析规则表中的 `BR-*` / `MR-*` 编号与测试章节中的覆盖引用，计算覆盖率；开启 `--strict-coverage` 时，只要存在任一未映射到测试用例的规则即返回非零退出码。
6. **敏感信息与本机路径红线扫描**：与仓库级 `scripts/check_secrets.py` 对齐正则，阻断凭据与绝对路径落盘。
7. **机器可读输出**：支持 `--json` 输出结构化统计（文件数、验证通过的引用数、Mermaid 图数、规则覆盖率与错误明细），便于接入 CI/CD。

### 2. 6 类隐式规则与暗逻辑必查清单（`references/hidden-rules-checklist.md`）

真实业务系统中，30%–50% 的关键边界逻辑藏在主流程 `if/else` 之外。v1.1.0 为两个 Skill 补齐了强制执行的 6 大暗逻辑排查清单，未命中的需明确写“未发现”，命中的必须写入规则表或异常分支：

1. **注解、切面与中间件（AOP / Middleware）**：`@Transactional` 传播级别与受检异常回滚坑、同类自调用事务失效、Redis/Redisson/DB 悲观锁粒度与抢锁失败策略、全局鉴权/限流/租户拦截、重试与熔断降级默认值。
2. **数据库与 ORM 隐式约束**：`UNIQUE KEY` 联合唯一索引承载的防重规则、字段默认值、全局软删除 `is_deleted = 0`、`version` 乐观锁失败策略、MyBatis `<if>` / `<where>` 参数为空时退化为全表扫描的风险。
3. **配置中心、特性开关与魔法值**：区分“代码兜底默认值”与“线上配置中心覆盖值”（必须写明配置键 + 代码默认值并标注线上值待确认）、灰度开关、枚举类附带权重与状态流转表。
4. **异步、消息队列与定时任务**：MQ ACK 语义/重试/死信队列/消费幂等键、`TransactionSynchronization` 或 Outbox 防脏事件机制、Cron 表达式来源、防重入锁与 `LIMIT` 单批上限。
5. **下游接口与外部契约**：RPC/HTTP 超时阈值、特定下游错误码触发的本地重试/标记失败/资源退还、批量部分成功时的补偿策略。
6. **冲突与死代码显式打标**：禁止静默选边，发现异常必须使用统一标签记录：
   - `⚠️ 实现冲突`：多入口（App / 后台 / 定时任务）对同一实体执行了不一致的规则；
   - `⚠️ 注释与实现不符`：注释描述与实际执行逻辑相反或字段不符（以代码为准并列出冲突点）；
   - `⚠️ 疑似死代码`：存在规则分支或开关但无任何可达调用路径。

### 3. 架构精简、多语言映射与图谱降级

- **路由与规范解耦**：精简两个 `SKILL.md` 为触发路由与红线约束，将详细执行过程沉淀到 `prompts/*.md` 的 5 阶段 SOP 中，避免指令重复漂移。
- **多语言符号映射与静态降级**：在 `references/graphify-and-evidence.md` 与 `references/module-discovery.md` 中补充 Java/Spring、Go、TypeScript/Node、Python 四类主流栈的入口与符号映射规则，并明确 Graphify 图谱过期校验与不可用时的静态符号检索降级路径。

### 4. 大项目可扩展性：自动分章、增量 Diff 与账本契约

- **大项目自动分章**：全项目扫描中，模块数 `≤8` 输出单文件集成基线；`>8` 时自动分章为 `docs/business-rules/README.md` + `modules/<mod>.md`，避免单文档超长导致上下文退化。
- **标准 CSV/JSON 规则账本**：支持在 Markdown 主稿之外按标准字段导出规则账本，方便直接导入测试平台、飞书多维表格或知识库。
- **增量 Diff 模式**：日常需求迭代无需全量重扫。传入 `git diff` 范围后，Skill 仅追踪变更文件的影响半径，局部刷新对应模块规则，并输出结构化的**《规则变更影响单》**（新增/修改/删除规则 + 精准回归测试清单）。

### 5. 黄金样板、5 例 Eval 契约、Fixture 样例与 CI

- **完整颗粒度黄金样板**：重写 `examples/project-rules-example.md` 与 `examples/module-rules-example.md`，从骨架示例升级为包含真实表格 Schema、Mermaid 图、暗逻辑标注与双向测试追溯的参考标杆。
- **Eval 回归集扩容（3 → 5 例）**：两个 Skill 均新增 `edge-hidden-rules-and-conflicts.yaml`（验证暗逻辑与冲突打标）和 `incremental-diff-update.yaml`（验证增量 Diff 刷新）。
- **包校验器统一加固**：升级两份 `scripts/verify_skill_package.py`，与 `scripts/check_secrets.py` 统一敏感信息正则，新增 `SKILL.md` 相对 Markdown 链接校验及 `evals/eval.yaml` 全量用例存在性检查。
- **端到端 Fixture 与 GitHub Actions CI**：新增微型业务样例工程 `fixtures/mini-lead-dispatch/`（包含 `app/dispatch.py`、`app/config.yaml`、`sql/schema.sql` 及基准稿 `docs/expected-module-rules.md`），并通过 `.github/workflows/ci.yml` 在 Python 3.9 与 3.12 环境下自动运行 `make check` 与 `make test-fixture`。

## 四、快速开始与常用命令

### 1. 仓库全量校验与门禁自测

```bash
# 运行全部 Skill 包契约（各 5 例 Eval + 链接校验）+ 敏感信息扫描 + Fixture 产出文档门禁
make check

# 仅运行内置 Fixture 端到端门禁测试
make test-fixture

# 清理构建产物、执行全量校验并打包 wheel/sdist
make code-clean
```

### 2. 对任意产出文档运行质量门禁

```bash
# 方式一：直接调用 Skill 内置脚本
python3 codebase-graph-module-rules/scripts/verify_rules_doc.py \
  --doc docs/lead-dispatch-rules.md \
  --repo /path/to/target-project \
  --mode module \
  --strict-coverage

# 方式二：安装 wheel 后使用 CLI 命令（支持单文件或分章目录）
verify-rules-doc --doc docs/business-rules/ --repo . --mode business --strict-coverage --json
```

在 `fixtures/mini-lead-dispatch` 上的实测输出如下：

```text
OK: rules doc passed (module mode) | refs=17/17 | mermaid=1 | rule-test coverage=100.0% (4/4)
```

### 3. 在 AI 代理中的典型触发方式

- **全项目基线扫描**：`请扫描项目代码，先建 Graphify 图谱，排查隐式规则并按模块输出业务规则、源码来源、流程图与测试范围。`
- **单模块深挖**：`请针对线索分配与排序规则，先建 Graphify 图谱，明确空值与并列行为，输出详细业务规则和 P0/P1 测试矩阵。`
- **增量 Diff 刷新**：`基于 git diff HEAD~1..HEAD 只刷新受影响模块的业务规则，并输出规则变更影响单和回归测试清单。`

## 五、总结与后续规划

v1.1.0 的核心思路是**用确定性的工程机制兜住大模型的不确定性**：用 5 阶段 SOP 与 6 类暗逻辑清单提升“查得全、写得准”的上限，用 `verify_rules_doc.py` 质量门禁、5 例 Eval 契约与 Fixture CI 守住“不编造、不偷懒、可追溯”的下限。

下一阶段计划将这两个 Skill 正式发布至社区 Skill 注册表，并持续沉淀更多复杂业务场景的基准样例。

---

`#KnowledgeBase` `#AI-Agent` `#Skill-Engineering` `#Graphify` `#PRD` `#Quality-Gate` `#Codebase-Analysis` `#OpenSource`
