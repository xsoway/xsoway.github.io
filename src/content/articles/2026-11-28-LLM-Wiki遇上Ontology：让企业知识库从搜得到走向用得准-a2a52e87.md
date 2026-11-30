---
title: "LLM Wiki 遇上 Ontology：让企业知识库从“搜得到”走向“用得准”"
created: "2026-11-28"
tags: ["- KnowledgeBase"]
category: "- Alan の手札"
published: true
---

# LLM Wiki 遇上 Ontology：让企业知识库从“搜得到”走向“用得准”

很多团队都已经把内部文档接进了大模型，也搭好了 RAG（检索增强生成）。平时查个制度、问句接口说明，系统基本能答个七八分。

但真正用到研发测试、需求影响评估和业务分析一线时，问题很快就会暴露出来。比如你问一句：

> “结算页测试范围整理下”
> “高意向商机分配的区域规则是什么？和上个版本有什么区别？”

这时候，纯 RAG 往往就开始“装懂”或者漏召了：

* 文档里写的是 `核心商机`，业务口头喊的却是“高意向客户”或“重点线索”——向量相似度根本拉不齐；
* 同一个规则前后改过三版，系统同时召回三段话，不知道哪一版今天生效；
* 更麻烦的是，改了“结算页”，它不知道顺藤摸瓜去查关联的“订单履约流程”“优惠券核销”和“风控校验”。

**资料很多，但知识没有被组织成机器能理解、能校验、能行动的业务结构。**

最近我们在自研的独立 LLM Wiki 知识库平台中，把 **Ontology（知识本体）** 从最初的“词典检索扩展”，完整升级到了包含 **结构化 Schema、双层索引、演进防呆闭环、有界 ReAct 编排、Eval 2.0 消融评测与 MCP 两级发现** 的工程体系。

这篇文章不讲晦涩的语义网理论，直接按一线工程视角拆透：**本体是什么、为什么要做、完整方案与流程图、两次真实踩坑与可行性评估，以及 1,115 个实体和 Golden Eval 0.971 的实测成果。**

## 一、大白话讲透：Ontology 到底是什么？和 RAG、LLM Wiki 是什么关系？

一提 Ontology（本体），很多人第一反应是学术论文里的 OWL、RDF、三元组推理机，觉得太重、不接地气。

但在企业知识库工程里，你完全可以把它理解成**三本合在一起的机器可读账本**：

1. **业务术语总字典（解决消歧）**：记录每个核心业务对象的唯一 `id`、标准名和所有别名。比如 `entity.priority_lead` 挂着别名 `核心商机 / 高意向线索 / 重点客户`，不管用户怎么口语化提问，系统都能稳定映射到同一个业务对象。
2. **版本与口径账本（解决冲突）**：记录一条规则从哪天生效（`valid_from`）、替代了哪个旧版本（`replaces`）、当前是未复核草稿还是已核验正式规则（`status: draft / stable / deprecated`）。
3. **业务关系地图（解决关联）**：用有向边显式记录对象之间的依赖（`belongs_to`、`depends_on`、`queried_by`）。改了一个模块，系统能顺着 1 跳关系自动找全关联影响面。

很多人会问：既然已经有 RAG 和 LLM Wiki 了，为什么还要多一层 Ontology？三者的定位其实完全互补：

| 层次 | 核心职责 | 处理时机 | 解决的问题 | 单独使用的短板 |
| --- | --- | --- | --- | --- |
| **RAG（混合检索）** | 从大规模原文/切片中**找证据** | 查询时实时召回 | 长尾问题、原始依据定位 | 切片断义、同义词漏召、多版本冲突 |
| **LLM Wiki** | 把新资料提前编译成互联页面，**沉淀认识** | 资料入库/编译期 | 跨文档总结、组织记忆积累 | 缺乏严格机器约束，容易随迭代漂移 |
| **Ontology（本体）** | 定义实体、别名、版本、关系与工具约束，**统一业务语言** | 编译期建模 + 查询期解析 | 术语消歧、口径版本、关系导航、工具参数绑定 | 不存业务明细，需配合 Wiki/RAG 提供证据 |

一句话总结：**RAG 负责找证据，LLM Wiki 负责沉淀认识，Ontology 负责统一语言与关系约束。**

## 二、落地目的与四条工程红线

在知识库平台中引入本体，我们的目的非常克制且具体：

1. **提升检索召回稳定性**：消除“换个业务说法就搜不到”的别名盲区；
2. **支撑复杂问题多跳分析**：让影响范围评估、跨模块对比能顺着实体关系自动补查；
3. **防止知识库随时间腐化**：用结构化约束和人工审核闭环，管住重复概念、过期口径和无证据断言；
4. **让下游 Agent 真正可用**：通过 MCP 暴露标准化的实体解析和两级工具说明，供 AI IDE（用例生成、需求评审、知识查询）直接消费。

同时，从设计第一天起我们就锁死了 **4 条工程红线**：

* **`01-raw` 绝对只读**：原始资料任何情况下不覆盖、不回滚；
* **`04-wiki` 编译只读**：只由编译脚本产出，LLM 绝不直接改写 Wiki 正文或本体文件；
* **存量平滑兼容**：知识库已有 1,100+ 篇存量概念/实体页，新规范必须渐进兼容，不能一上来全库报红；
* **全链路优雅降级**：无 LLM Key、无 Rerank Key 或未建预编译索引时，系统全部可降级运行，绝不 500。

## 三、整体架构与核心流程图

### 图 1：知识资产、Ontology 2.0 与三大消费出口全景

```mermaid
flowchart TD
  subgraph L1[原始与清洗层]
    RAW["01-raw 原始资料只读"] --> NORM["02-normalized 清洗归位"]
    PROP["ontology_proposals.json 提案审核"] -->|"人工通过写草稿"| NORM
  end

  subgraph L2[编译与治理层]
    NORM --> COMP["wiki_compile.py 编译"]
    COMP --> WIKI["04-wiki 只读知识页"]
    WIKI --> LINT["wiki_lint.py 9项约束检查"]
    WIKI --> IDX["ontology_index_build.py 索引构建"]
    IDX --> OJSON["05-index/ontology_index.json 全局索引+邻接表"]
  end

  subgraph L3[查询与行动消费层]
    OJSON --> HYB["混合检索本体术语扩展"]
    OJSON --> REACT["有界 ReAct 编排器"]
    OJSON --> MCP["MCP Server 6工具与两级发现"]
    OJSON --> UI["Web 本体工作台"]
  end
```

### 图 2：一次自然语言查询的端到端检索与有界 ReAct 流程

```mermaid
flowchart TD
  Q["用户提问"] --> CLF["IntentClassifier 意图与复杂度分流"]
  CLF -->|"简单问题 fast-path"| S1["单轮全通道检索"]
  CLF -->|"复合问题 complex"| R1["ReAct 步1：任务拆解 + ontology_resolve 局部子图"]
  R1 --> S1

  subgraph RET[核心多通道检索]
    S1 --> KW["领域种子词精准切词 + LLM 意图扩展"]
    KW --> ONT["本体术语检索 Ontology 精确+整词去重叠"]
    ONT --> VEC["向量召回 hashing TF-IDF"]
    ONT --> BM25["BM25 召回含 aliases 3x权重"]
    ONT --> KEY["Keyword 精确召回"]
    VEC --> RRF["RRF 三路融合"]
    BM25 --> RRF
    KEY --> RRF
    RRF --> RRK["Rerank 精排 / 降级 RRF"]
    KW --> GRAPH["LLM-Wiki + Graphify + Fine-Graph 兜底"]
  end

  RRK --> MERGE["首轮证据合并去重保底"]
  GRAPH --> MERGE
  MERGE --> CHECK{"是否复合问题且覆盖不足且步数小于3"}
  CHECK -->|"是"| R2["ReAct 步2-3：按子查询/本体1跳邻域 fast 补查"]
  R2 --> MERGE
  CHECK -->|"否"| GEN["AiService 综合证据生成回答"]
  GEN --> VER["生成后证据与版本验证 verify_answer_evidence"]
  VER --> OUT["输出答案 + Trace + 验证标签/风险提示"]
```

### 图 3：Ontology 2.0 持续演进与防呆审核闭环

```mermaid
flowchart TD
  NEW["新需求/规则/会议纪要"] --> RES["提取全局索引 + 1跳局部子图上下文"]
  RES --> LLM["LLM 缺口发现与结构化提案 / 规则降级"]
  LLM --> GUARD{"三类防呆校验"}
  GUARD -->|"重复ID或别名"| W1["标记：防过度扩展警告"]
  GUARD -->|"非标准 domain_type"| W2["标记：防概念混淆警告"]
  GUARD -->|"缺 predicate/target 或 replaces 成环"| W3["标记：防缺失约束警告"]
  W1 --> QUEUE["写入 02-normalized/wiki/ontology_proposals.json"]
  W2 --> QUEUE
  W3 --> QUEUE
  GUARD -->|"无异常"| QUEUE
  QUEUE --> REV["前端本体页人工审核"]
  REV -->|"驳回"| REJ["标记 rejected 留档"]
  REV -->|"通过"| DRAFT["写入 02-normalized/wiki/ontology/ 实体草稿"]
  DRAFT --> REB["编译 04-wiki + 重建 ontology_index.json"]
```

## 四、六大核心模块的工程实现细节

### 1. 轻量化实体 Schema 与 `wiki_lint.py` 九项防呆

我们直接扩展 `04-wiki/{concepts,entities,moc}` 页面的 YAML frontmatter，不引入外部图数据库，用纯文本即完成结构化建模：

```yaml
---
id: entity.priority_lead            # 全局唯一实体 ID
title: 核心商机
type: entity                        # 沿用 OKF type
domain_type: BusinessEntity         # 业务大类：BusinessEntity/Concept/Metric/Rule/Event/Tool/MOC
aliases: [高意向线索, 重点客户]       # 别名列表，参与 3× BM25 加权与实体消歧
status: stable                      # draft | stable | deprecated
verified: true
valid_from: 2026-01-01              # 生效日期（支持 as_of_date 时点过滤）
replaces: entity.priority_lead_v1   # 旧版本替代链
stale_after: 90d                    # 保鲜期
relations:                          # 显式有向关系边
  - predicate: belongs_to
    target: concept.lead_conversion
  - predicate: queried_by
    target: tool.evidence_query
---
```

在 `knowledge-base/scripts/wiki_lint.py` 中，我们在原有 OKF 规范（A1）、保鲜期检查（A3）和无证据断言比例检测（A4）之后，新增了第 9 项检查 **`check_ontology_constraints()`**：

* **重复 `id` 校验**：跨 `concepts / entities / moc` 扫描，同一 `id` 出现在两个文件即报错；
* **`replaces` 环路与自指检测**：沿替代链做有向图遍历，拦截 `A -> A` 或 `A -> B -> A` 循环替代；
* **日期格式校验**：验证 `valid_from / effective_from` 合法性（`YYYY-MM-DD`）；
* **关系完整性校验**：要求每条 `relations` 必须同时具备 `predicate` 和 `target`，且对未声明新字段的存量页面完全免检，零误报。

### 2. 双层本体索引：`ontology_index_build.py` + `OntologyResolveService`

`knowledge-base/scripts/ontology_index_build.py` 会在编译期生成 `05-index/ontology_index.json`，数据结构清晰轻量：

```json
{
  "schema_version": "2.0",
  "project": "demo-kb",
  "stats": {
    "entity_count": 1115,
    "alias_count": 1067,
    "relation_count": 0
  },
  "entities": {
    "entity.priority_lead": {
      "id": "entity.priority_lead",
      "title": "核心商机",
      "domain_type": "BusinessEntity",
      "aliases": ["高意向线索", "重点客户"],
      "status": "stable",
      "valid_from": "2026-01-01",
      "replaces": "entity.priority_lead_v1",
      "source_path": "04-wiki/entities/核心商机.md"
    }
  },
  "alias_index": {
    "核心商机": ["entity.priority_lead"],
    "高意向线索": ["entity.priority_lead"]
  },
  "adjacency": {
    "entity.priority_lead": [
      {"predicate": "belongs_to", "target": "concept.lead_conversion", "direction": "out"}
    ]
  }
}
```

后端 `OntologyResolveService` 提供两个核心端点：

* `POST /api/wiki/{project}/ontology/resolve`：按文件 `mtime` 缓存预编译索引（缺失时自动降级为 `live_scan` 实时扫描），支持自然语言精确/别名/子串三级匹配、`as_of_date` 时点版本过滤，并返回每个命中实体的 **1 跳结构关系与 `wikilinks`**；
* `POST /api/wiki/{project}/ontology/rebuild`：一键触发索引重建并立即刷新内存缓存。

### 3. 混合检索中的本体术语扩展（精度优先的收敛策略）

在 `HybridSearchService.search()` 中，本体检索作为独立 trace 环节「本体术语检索（Ontology）」运行在三路召回之前：

1. 加载 `concepts / entities / moc` 的 `title + aliases` 进程级词典；
2. 仅保留**精确命中**（术语 = 关键词 seed）和**query 整词命中**（术语完整出现在原句中），并按长度降序做 **query 位置贪心去重叠**（等长时靠后术语优先，防止宽泛前缀词遮蔽核心业务动作词，如避免 `"区域商机"` 遮蔽 `"商机分配"`）；
3. 扩展词封顶 `16` 个，并入 BM25 与 Keyword 召回；同时 frontmatter 中的 `aliases` 在 BM25 中享有 **3× 词频权重（`ALIAS_BM25_WEIGHT = 3.0`）**，让术语精确命中显著强于正文偶发沾边。

### 4. 本体演进闭环：LLM 缺口发现 + 三类防呆 + 人工审核

参考“大型本体不可整库塞给 LLM”的工程实践，`OntologyEvolutionService` 的工作流如下：

1. 先调用 `OntologyResolveService` 提取新文本关联的局部实体与 1 跳关系作为上下文；
2. 让 LLM 对比新文本与局部上下文，产出结构化提案（`add_entity / add_alias / add_relation / deprecate_replace`）；无 LLM 时降级为规则高频未覆盖词候选；
3. 每条提案自动过**三类防呆校验**，把告警直接挂在提案对象上供审核人一眼识别；
4. 人工在前端点「通过」后，仅将标准 Markdown 草稿写入 `02-normalized/wiki/ontology/`，并留存提案来源、审批人与时间戳。

### 5. 查询链 2.0：快慢分流 + 有界 ReAct + 生成后验证

* **复杂度分流（`IntentClassifier.classify_complexity`）**：单实体/单规则问题直接走现行单轮链路，**零额外延迟**；命中“对比/区别/差异/以及/同时/影响哪些/原因/归因”或多子句的复合问题，自动拆出子查询进入 `ReactOrchestrator`。
* **有界 ReAct（上限 3 步）**：第 1 步先做本体消歧并完整保留首轮主检索证据（绝不破坏既有排序）；第 2–3 步仅针对未覆盖的子查询或本体 1 跳邻接实体，以 `fast` 策略定向补查并去重追加。
* **生成后证据与版本验证（`AiService.verify_answer_evidence`）**：在答案生成后自动核查四类风险——无证据（`insufficient`）、仅 1 条证据覆盖不足、包含 `[未复核]` 草稿、全为 `AMBIGUOUS` 弱线索，并将核验结论写入 trace 末环和响应字段。

### 6. MCP 工具知识化与两级发现

在 `mcp/server.py` 中，我们将工具从 4 个扩展到 **6 个**（`wiki_chat`、`evidence_query`、`evidence_read`、`ontology_resolve`、`admin_ingest`、`tool_help`），引入两级发现：

* **一级目录（`tools/list`）**：只暴露精简名称、一句话描述与核心参数，节省调用方上下文 Token；
* **二级详情（`tool_help(tool_id)`）**：按需返回 `risk_level`（`read_only` / `write_requires_confirm`）、`entity_types`、`preconditions`（如“建议先调用 `ontology_resolve` 确认实体与生效版本”）、`output_fields` 与完整调用示例。

## 五、可行性评估与两次真实踩坑复盘

### 踩坑 1：盲目做“子串扩散”，导致 Golden Eval 关键样本直接回归

第一版实现本体扩展时，我们曾加了一条看似合理的规则：只要关键词是某个本体标题的子串，就把该本体标题拉进检索词。

结果一跑 15 题 Golden Eval 立刻发现异常：某些超长 MOC 标题（例如“渠道合作伙伴品牌升级三期排期-pmo”）被短词触发扩散进检索词，直接稀释了 RRF 排序，导致决定性业务规则文档（如 `区域商机分配规则.md`）掉出前排，引发关键业务样本与核心规则回归用例双双掉分。

**工程结论**：本体扩展必须宁缺毋滥。弃用子串扩散、改为“精确 + 整词去重叠”后，核心样本立刻恢复基线，平均分稳在 `0.971`。

### 踩坑 2：一次真实查询 `"结算页测试范围整理下"` 暴露的链路脱节

系统跑通后，我们用一条非常日常的测试提问 `"结算页测试范围整理下"` 做了全链路 trace review，一眼揪出三个隐蔽问题：

1. **规则切词“哑火”**：`_extract_keywords` 只查了硬编码种子词，漏读了 `api/config/domain_terms.json` 里明明配好的业务种子词；正则遇到无标点纯中文句，把整句话切成了 1 个 9 字大词，直接导致 **`Keyword 召回 = 0`**，向量召回飙到 **1,253 条噪音**。
2. **本体词典缺口现形**：排查 `ontology_index.json`（1,115 个实体）发现 **0 条包含该页面词条**，所以第 3 步「本体术语检索」直接跳过（命中 0）。
3. **Trace 展示失真**：后端第 1 步 LLM 意图识别其实已经联想出了关联业务词（所以后半段 Wiki 和图谱通道才召回了 79 条候选），但 trace 的 `keywords` 字段仍然只回传了原始规则词，导致前端看不出 LLM 实际扩了什么词。

**修复后**：`_extract_keywords` 自动合并 `domain_terms.json` 的全部 `seed_terms`（严格只匹配原句出现的词，绝不混入 `related` 泛词，守住 Golden Eval 排序），自动剔除含任务泛词的无标点超长整句，并在 trace 中区分展示规则核心词与 LLM/领域扩展词。

### 为什么这套方案对中小团队高度可行？

| 评估维度 | 传统重型知识图谱（Neo4j + OWL） | 轻量化 Ontology 2.0 方案 |
| --- | --- | --- |
| **基础设施成本** | 需独立部署图数据库、推理机与同步管道 | 纯文件系统 + `ontology_index.json` + Python 标准库，零外部依赖 |
| **存量文档改造成本** | 需全量实体清洗与迁移，周期数月 | 渐进式兼容，1,100+ 存量页面零报错，按需补字段与别名 |
| **LLM 依赖与容错** | 强耦合大模型，无 Key 或超时即不可用 | 提案、解读、意图拆词、Rerank 与索引读取全链路支持规则降级 |
| **回归质量保障** | 靠人工抽测，容易“改好一题、改坏三题” | 15 题 Golden Eval CI 护栏 + Eval 2.0 固定支架消融矩阵 |

## 六、前端「本体（Ontology）」操作页实战指南：怎么用、起什么作用、适合哪些场景

很多团队把本体做成纯后台配置后，一线产品和测试根本不知道“本体里到底存了什么、为什么没命中、新词怎么加进去”。因此我们在前端与「问答」「评估」并列，单独做了一个可视化工作台——**「本体（Ontology）」标签页（`OntologyPanel.tsx`）**。

### 1. 页面分区与核心控件速查

整个操作页分为上下两块：**上半区负责“查与建”（实时排查与索引刷新），下半区负责“改与审”（新术语演进与人工把关）**。

| 页面区域 | 核心控件 / 按钮 | 后台动作 | 解决什么实际问题 |
| --- | --- | --- | --- |
| **上半区：实体消歧与局部子图** | 业务词/问题输入框 + **「解析本体实体」** | 调用 `POST /ontology/resolve` | 查清系统认不认识某个业务词、命中了哪个标准 `id`、走的是精确命中还是别名消歧 |
| **上半区：实体消歧与局部子图** | **时点过滤（`YYYY-MM-DD`）** | 按 `valid_from <= as_of_date` 过滤 | 回溯历史某天的有效业务口径，避免拿新上线规则去解释老数据 |
| **上半区：实体消歧与局部子图** | **「重建本体索引」** | 调用 `POST /ontology/rebuild` 重写 `05-index/ontology_index.json` | 编译完新知识库后一键刷新预编译索引，恢复 O(1) 秒查（未建索引时页面会标橙色“实时扫描降级”） |
| **上半区：实体消歧与局部子图** | 结果表 **展开行（`+`）** | 展示 1 跳 `relations` 与 `wikilinks` | 一眼看清该实体连着哪些上下游概念、被哪个旧版本替代，辅助测试做影响面分析 |
| **下半区：演进提案与人工审核** | 新文档输入框 + 来源标识 + **「发现本体缺口并生成提案」** | 调用 `POST /ontology/proposals/generate` | 把新 PRD/需求/会议纪要与现有局部本体比对，自动挑出尚未建模的新实体、新别名或缺失关系 |
| **下半区：演进提案与人工审核** | 提案列表 **三类防呆 Tag** + **「通过 / 驳回」** | 调用 `POST /ontology/proposals/{id}/review` | 自动预警重复创建、类型混淆或关系缺失；人工点「通过」只落盘草稿到 `02-normalized/wiki/ontology/`，绝不污染 `04-wiki` 与 `01-raw` |

### 2. 四个高频使用场景（手把手操作步骤）

* **场景一：日常知识问答（零操作，后台自动增益）**
  * 平时查规则、评估测试范围时，不需要专门点进「本体」页，直接在「问答」页提问即可。本体会在后台自动完成术语扩展，并在复合问题时为多步 ReAct 提供 1 跳关联实体。
  * 展开回答下方的「查询节点流程」，看到 `本体术语检索（Ontology）` 命中了具体术语与出处路径，就说明本体已经生效。
* **场景二：排查“为什么某个业务词搜不到”（30 秒定位盲区）**
  1. 切换到「本体（Ontology）」页，在顶部输入框键入刚才漏召的词（例如 `结算页` 或 `高意向线索`）。
  2. 点击 **「解析本体实体」**，查看统计卡片（命中实体数 / 全局实体总数 / 索引来源）和下方结果表。
  3. 如果命中为 `0`（就像前面 `"结算页"` 的排查案例），说明知识库里还没把该词建为实体或挂入别名；如果命中了但来源不对，直接点开该行查看 `aliases`、摘要和 `source_path`，精准定位该改哪份文档。
* **场景三：按历史日期核对规则口径（防新旧规则串味）**
  1. 在时点过滤框填入历史日期（如 `2026-03-01`），再点击 **「解析本体实体」**。
  2. 所有 `valid_from` 晚于 `2026-03-01` 的新版实体会自动被过滤掉，同时保留老版本与替代链（`replaces`）标注，方便核对历史版本的口径差异。
* **场景四：新需求/新业务上线，安全沉淀新术语（演进闭环）**
  1. 滚动到下半区「本体演进提案与人工审核」，把新 PRD、规则变更或会议纪要粘贴进文本框，填好来源标识（如 `prd_2026Q4.md`）。
  2. 点击 **「发现本体缺口并生成提案」**，系统自动产出候选提案并打上待审计数徽标。
  3. 人工扫一眼每条提案的「表达缺口与理由」，重点留意黄色防呆告警标签（`防过度扩展 / 防概念混淆 / 防缺失约束`）：合理且无误的点 **「通过」**（自动写入 `02-normalized/wiki/ontology/`），冗余或噪音点 **「驳回」**。
  4. 在「数据维护」执行编译后，回到本页点一次 **「重建本体索引」**，新术语立刻进入全库检索与 ReAct 关联网络。

## 七、实测成果与落地效果

截至目前，P0（Eval 2.0 + Ontology 2.0 基础）与 P1（本体演进闭环 + 有界 ReAct + 生成后验证）已在平台全栈落地，实测数据如下：

### 1. 量化指标与回归护栏

| 指标项 | 实测结果 | 护栏 / 说明 |
| --- | --- | --- |
| **生产级知识库预编译本体规模** | **1,115 个实体 / 1,067 条别名索引** | `05-index/ontology_index.json` 秒级加载，O(1) 消歧 |
| **Golden Eval 平均命中率（15 题）** | **0.971** | 护栏 ≥ 0.95，不回归 |
| **零命中率** | **0.0%** | 护栏 ≤ 10%，无完全漏召 |
| **核心业务样本（支付/电子合同/消息通知）** | **全 1.0** | 关键业务问答面零劣化 |
| **Eval 2.0 固定支架消融矩阵** | **5 组一键对比** | `baseline / no_ontology / no_llm_terms / no_rerank / no_graph` + 调用次数/Token/费用 |
| **MCP 标准化工具暴露** | **6 个工具** | 支持 `ontology_resolve` 与 `tool_help` 两级按需发现 |

### 2. 前端三大工作台落地效果

* **问答页（`ChatPanel.tsx`）**：新增「多步 ReAct」开关，回答卡片上方直观展示 `ReAct N 步补查`、`证据已核验 / 证据提醒 / 证据不足` 状态标签与风险提示条，查询节点流程完整呈现本体命中出处、规则词/扩展词与验证结论。
* **评估页（`EvalPanel.tsx`）**：新增 4 项单次消融勾选框、「运行消融对比矩阵」一键对比表，以及 LLM/Rerank 调用次数与估算 Token/费用统计卡片，让每一次检索调优都能同时看清**精度、延迟和成本**。
* **本体页（`OntologyPanel.tsx`）**：新增独立「本体（Ontology）」标签页，上半区支持自然语言实体消歧、时点过滤、1 跳结构关系展开与一键重建索引；下半区提供“粘贴新文档 → 生成提案 → 三类防呆告警 → 人工通过/驳回”的演进工作台。

## 写在最后

做企业级知识库，最容易掉进的陷阱，是把精力全花在换更大的模型和写更长的 Prompt 上，却忽略了最基础的**实体治理与测量纪律**。

Ontology 的本质，是把散落在老员工脑子和零碎文档里的隐性业务常识——别名映射、版本替代、模块关联和工具边界——变成机器可读、可校验、可演进的显性结构。不需要一开始就追求大而全的知识图谱，从一个轻量 JSON 索引、一份带防呆规则的演进闭环、一套可消融的评测护栏做起，企业知识库就能真正跨越分水岭：**从“能搜到几段话”，走向“懂业务、用得准、敢行动”。**

---


`#Ontology` `#知识本体` `#LLM-Wiki` `#企业知识库` `#RAG优化` `#AI-Agent` `#ReAct` `#MCP` `#大模型工程实践` `#测试效能`
