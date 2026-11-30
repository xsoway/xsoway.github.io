---
title: "基于 LLM/Agent 的生产问题预测与影响面分析：从混合架构到 Brier Score 回测闭环"
created: "2026-11-29"
tags: ["- KnowledgeBase"]
category: "- Alan の手札"
published: true
---

# 基于 LLM/Agent 的生产问题预测与影响面分析：从混合架构到 Brier Score 回测闭环

做团队知识库和运维/测试效能平台，很多项目走到一定阶段都会遇到同一个瓶颈：**历史生产问题台账已经沉淀了上千条，也能通过 RAG 正常检索，但价值始终停留在“事后查档案”**。

一线研发、测试和业务支持真正关心的问题，往往发生在查完历史记录的下一秒：

* 这类故障过去 30 天是不是在抬头？未来一个月还会不会复发？
* 如果现在不彻底根治，它会沿着业务链路顺藤摸瓜阻塞哪些下游环节？
* 历史上有没有根因相似、只是表现形态不同的“隐性连带问题”？
* 研发、测试、一线运营今天各自应该按什么顺序自查和止损？

换句话说，实际场景需要的不再只是一个“问答机器人”，而是一个挂在检索结果下游的 **预测与影响面分析节点（Prediction & Impact Analysis Node）**。

最近我在自研的独立 LLM Wiki 知识库平台中，从零设计并全栈落地了这套生产问题预测分析体系：包含 **结构化台账确定性统计引擎、三源融合影响链路扩散、分类型预测推理、前端可视化风险卡片与草稿安全写回、MCP 工具暴露，以及基于 Brier Score 的时间切分回测与事后回填闭环**。

这篇文章按工程实战视角，完整拆解这套方案的方法论依据、系统架构、核心代码实现、前端操作页用法，以及在 1,573 条真实生产台账上的实测数据与踩坑复盘。

## 一、为什么不能靠纯 LLM 提示词做预测？行业共识与三大范式

很多人做 AI 预测的第一直觉，是把检索出来的几段历史故障塞给大模型，写一句“请预测这个问题会不会复发、影响哪些模块”。但在真实生产环境里，这种做法几乎一定会翻车。

按照 [arXiv:2608.23058《LLM-based Agents for Forecasting and Prediction》](https://arxiv.org/pdf/2608.23058) 的系统性归纳，当前基于 LLM 的预测架构分为三大范式：

| 技术范式 | 核心机制 | 擅长场景 | 主要短板 |
| --- | --- | --- | --- |
| **1. 纯 LLM 上下文预测** | 直接把文本事件或历史片段塞进 Prompt 推理 | 极少量样本的定性头脑风暴 | 对微小输入扰动敏感，数值统计极易幻觉，消融实验中常跑不过基础统计基线 |
| **2. 工具与检索增强 Agent** | Agent 维护工作区，按需调工具拉取外部证据与图谱，将推理轨迹转为预测（[arXiv:2606.02497](https://arxiv.org/html/2606.02497v1)） | 事件驱动型故障归因、跨系统排障 | 若缺少结构化聚合工具，仍受限于长文本分块截断与召回不全 |
| **3. 混合系统（Hybrid System）** | **确定性代码/统计模型算基线趋势 + 图谱算拓扑传播 + LLM 做语义归因与综合决策** | 生产问题复发预测、风控预警、高可靠工程决策 | 工程链路比纯 Prompt 复杂，需要设计结构化索引与回测校准层 |

在实际排查生产问题台账时，还踩到一个极其隐蔽的工程坑：**单张 1,573 行 × 19 列的 Markdown 台账文件体积高达 518 KB，刚好贴近混合检索 `MAX_FILE_BYTES = 512 KB` 的跳过红线**。如果不做结构化索引和阈值调整，再新增几十条记录，全文检索就会把整张台账静默跳过；即便没跳过，切块后的文本碎片也让大模型根本无法准确数清“近 30 天出现了几次、还有几条未闭环”。

因此，这套架构的核心设计原则非常明确：**把“算数”交给确定性代码，把“链路”交给图谱与拓扑，把“语义归因与行动建议”交给 LLM，把“准不准”交给可打分的回测校准。**

## 二、整体架构与核心流程图

### 图 1：五层混合式预测分析全景架构

```mermaid
flowchart TD
  subgraph L1[离线编译与索引层]
    RAW["02-normalized 标准化台账表格"] --> BUILD["prod_issues_index_build.py"]
    BUILD --> IDX["05-index/prod_issues_index.json"]
    RAW --> WIKI["wiki_compile.py + ontology_index_build.py"]
    WIKI --> ONT["05-index/ontology_index.json"]
  end

  subgraph L2[在线统计与扩散层]
    Q["用户提问 / 已有问答结果"] --> STAT["IssueStatsService 确定性统计引擎"]
    IDX --> STAT
    Q --> CHAIN["业务上下游拓扑 + 历史共现 + 本体1跳邻域"]
    ONT --> CHAIN
  end

  subgraph L3[分类型预测与输出层]
    STAT --> PRED["IssuePredictionService 分类型预测节点"]
    CHAIN --> PRED
    PRED --> LLM["LLM 结构化JSON推理 / 无Key规则引擎降级"]
    LLM --> CARD["前端 PredictionCard 风险卡片与自查清单"]
    LLM --> MCP["MCP issue_predict 外部Agent工具"]
  end

  subgraph L4[沉淀与校准闭环层]
    CARD --> DRAFT["安全写回 02-normalized/wiki/predictions/*.md"]
    DRAFT --> FB["事后验证回填 occurred / prevented / not_occurred"]
    IDX --> BT["历史工单时间切分回测 Brier Score"]
  end
```

### 图 2：分类型预测决策路径与降级兜底流程

参考 [arXiv:2403.04123《Exploring LLM-based Agents for Root Cause Analysis》](https://arxiv.org/pdf/2403.04123) 按故障类型分流取证的思路，不同性质的生产问题复发机理完全不同，系统会按主导问题类型进入差异化推理路径：

```mermaid
flowchart TD
  START["输入：问题 + 确定性统计基线 + 候选影响链路"] --> ROUTE{"识别主导问题类型"}

  ROUTE -->|"上线问题 / 优化问题（研发Bug）"| T1["核查未闭环优化项 + 同节点近期变更风险"]
  ROUTE -->|"日常问题（三方与环境依赖）"| T2["核查外部通道抖动频次 + 限额/超时降级预案"]
  ROUTE -->|"使用问题（操作与流程缺口）"| T3["核查高频重复咨询 + 是否仅靠培训缺系统防呆"]

  T1 --> BASE["计算确定性基线概率与风险等级（0.15 ~ 0.92）"]
  T2 --> BASE
  T3 --> BASE

  BASE --> CALL{"调用 LLM 生成 7 段式结构化 JSON"}
  CALL -->|"成功且 JSON 合法"| MERGE["保留权威统计数值 + 融合语义归因与清单"]
  CALL -->|"无 Key / 超时 / 格式异常"| FALL["无缝降级为确定性规则引擎，标注 degraded=true"]
  MERGE --> OUT["输出可打分的 IssuePredictionResponse"]
  FALL --> OUT
```

### 图 3：时间切分回测与防“预测反噬”事后校准闭环

```mermaid
flowchart TD
  A["沉淀预测报告草稿 status: draft"] --> B["业务/研发按自查清单介入处置"]
  B --> C{"观察窗口结束：事后验证回填"}
  C -->|"真实复发"| O1["标记 occurred（计入 Brier y=1）"]
  C -->|"因提前预警被拦截"| O2["标记 prevented（排除 Brier 惩罚，防预测反噬）"]
  C -->|"自然未复发"| O3["标记 not_occurred（计入 Brier y=0）"]
  O1 --> SCORE["计算已结案 Brier Score 与校准分桶"]
  O3 --> SCORE
  O2 --> AUDIT["记录有效拦截案例，沉淀为组织防呆规则"]
```

## 三、全栈技术选型与核心算法清单

为了兼顾“开箱即跑、低运维成本、可观测可校准”，整套预测分析节点没有堆砌重型中间件，而是基于轻量全栈与确定性算法组合落地。各层具体采用的技术、协议与算法如下：

| 架构层级 | 具体技术 / 库 / 协议 | 承担的核心职责 |
| --- | --- | --- |
| **后端框架与强类型契约** | `Python 3`、`FastAPI`、`Pydantic v2`（`Literal` / `Field` 区间校验） | 暴露 `/predict`、`/predict/save`、`/predict/backtest`、`/predict/drafts` 等 REST 接口，强约束 7 段式可打分预测协议与回测数据结构 |
| **离线索引与轻量存储** | Python 标准库（`re`、`json`、`pathlib`、`collections.Counter`、`datetime`）+ `mtime` 进程级缓存 + **YAML Frontmatter Markdown** | 将 Markdown 长表编译为 `05-index/prod_issues_index.json` 实现毫秒级聚合查询；预测草稿与事后回填审计以纯文本 Markdown 落盘 `02-normalized/wiki/predictions/` |
| **混合检索与精排底座** | 本地三路召回（字符 `3-gram` + `zlib.crc32` 1024 维 Hashing TF-IDF 余弦 + `BM25` + 精确 `Keyword`）+ `RRF` 融合 + 可选 `bge-reranker-v2-m3` 精排 | 在无外部向量库依赖下完成中文语义与关键词召回；未配置精排 Key 时自动降级 RRF 排序 |
| **影响面与图谱扩散** | 有向业务状态流拓扑（1 跳上游/下游遍历）+ 历史共现频次统计 + **Ontology 2.0 索引（`ontology_index.json`）** + `Graphify` 知识图谱 | 显式推演上游诱因、下游受阻环节、跨模块隐性共现节点与本体 1 跳语义邻域 |
| **预测推理与模型接入** | OpenAI 兼容 LLM 客户端（`httpx`）+ **Structured JSON Output Prompting** + 确定性规则加权基线引擎 | 用规则引擎锁定统计先验概率与降级兜底，LLM 专注语义归因与分角色清单生成；模型异常时无缝降级零 500 报错 |
| **回测与概率校准算法** | **时间切分回测（Temporal Split）** + **Brier Score** $(p-y)^2$ + **技能分 BSS** + **Top-K 命中率** + 5 档等宽校准分桶 | 严格隔离切分点前后数据防泄露，量化评估排序区分度与概率校准误差，并在事后回填中排除 `prevented` 防预测反噬 |
| **外部 Agent 协议层** | **MCP（Model Context Protocol）JSON-RPC 2.0 over stdio**（纯标准库 `urllib.request`，零第三方 SDK 依赖） | 暴露 `issue_predict` 工具与 `tool_help` 两级发现目录，供外部编码/运维 Agent 直接调用 |
| **前端交互与可视化** | `React`、`TypeScript`、`Ant Design`（`Card` / `Descriptions` / `Table` / `Checkbox` / `Collapse` / `Steps` / `Tabs` / `Modal`）、`Axios` | 问答页按需渲染结构化风险卡片与可勾选自查清单；评估页双 Tab 承载回测统计、校准分桶表与事后回填弹窗 |

### 三个务实的工程选型取舍

* **为什么用 `JSON 索引 + mtime 缓存`，而不直接上 Elasticsearch / ClickHouse 或 Prophet 时序模型？** 中小规模生产台账通常在千级到数万级记录之间，全量 JSON 解析配合文件 `mtime` 进程级缓存耗时仅毫秒级，零额外运维组件；且历史故障数据按节点切分后样本稀疏，确定性滑窗统计（30/90 天环比 + 未闭环积压 + 分类型规则）比强行拟合复杂时序模型更稳定、可解释性也更强。
* **为什么用“确定性基线 + Structured JSON LLM”，而不是纯 Function Calling 多轮自由规划？** 预测场景最怕数值幻觉与延迟不可控。把统计与图谱遍历前置为确定性流水线，再把结果作为只读硬约束交给单次 Structured JSON 推理，既能把响应时间压在可控区间，也能保证无 LLM Key 时 100% 优雅降级。
* **为什么 MCP 服务端坚持纯 Python 标准库实现？** 避免引入额外 SDK 版本冲突，任何装有 Python 3 的环境都能一行命令启动 stdio JSON-RPC 2.0 进程，通过 HTTP 转发复用同一套 FastAPI 业务逻辑。

## 四、五大核心开发技术方案详解（附关键代码）

### 1. 结构化台账索引与确定性统计引擎

为彻底告别“让大模型数表格”的幻觉，编译期与查询期做了两层加固：

* **解除大表静默截断红线**：将混合检索服务 `HybridSearchService` 的 `MAX_FILE_BYTES` 从 `512 KB` 提升至 `2 MB`，确保大型生产台账不会被静默跳过。
* **离线结构化索引编译器（`prod_issues_index_build.py`）**：自动扫描 `02-normalized/wiki/` 下的 Markdown 表格，通过中英文表头别名映射识别生产问题记录表，标准化日期与 `is_unresolved` 积压状态，产出 `05-index/prod_issues_index.json`，并挂入 `wiki_compile.py` 编译收尾自动重建。
* **在线确定性统计服务（`IssueStatsService`）**：以台账最新日期为基准，确定性算出**命中总数、近 30/90 天频次、环比趋势、未闭环积压数、主导问题类型及 Top 8 典型历史单**，作为不可篡改的硬约束上下文喂给下游预测节点。

关键代码片段（确定性时间窗与趋势统计）：

```python
# api/app/services/issue_stats_service.py（核心聚合片段）
ref_date = self._parse_date(global_stats.get("date_max", "")) or date.today()
d30 = ref_date - timedelta(days=30)
d60 = ref_date - timedelta(days=60)
d90 = ref_date - timedelta(days=90)

recent_30d = prev_30d = recent_90d = unresolved = 0
by_type, by_node, by_action = Counter(), Counter(), Counter()

for rec in matched:
    dt = self._parse_date(rec.get("feedback_date_norm", ""))
    if dt:
        if dt >= d30:
            recent_30d += 1
        elif dt >= d60:
            prev_30d += 1
        if dt >= d90:
            recent_90d += 1
    if rec.get("is_unresolved"):
        unresolved += 1
    if rec.get("issue_type"):
        by_type[rec["issue_type"]] += 1
    if rec.get("node"):
        by_node[rec["node"]] += 1
    if rec.get("action_suggestion"):
        by_action[rec["action_suggestion"]] += 1

trend = self._compute_trend(len(matched), recent_30d, prev_30d, recent_90d)
```

### 2. 三源融合的影响面与链路扩散

传统向量 RAG 只能召回字面相似的段落，抓不到跨模块传导风险。参考微软与思科在事故与变更管理中的 GraphRAG 实践（[Microsoft Data Science](https://medium.com/data-science-at-microsoft/graphrag-powered-ai-agent-interfaces-real-world-applications-in-incident-and-change-management-01f489ccac93)、[Cisco Outshift](https://outshift.cisco.com/blog/ai-ml/how-graphrag-closes-gaps-around-traditional-rag-for-platform-engineers)），该节点采用三源融合计算候选影响面：

1. **业务上下游链路图**：内置核心交易与履约状态流拓扑（如 `定价规则 → 采购下单 → 质检验收 → 财务付款 → 入库调拨 → 商品上架 → 营销触达 → 交易下单 → 合同签署 → 支付收款 → 财务结算 → 履约发货 → 退单退款`），沿当前故障节点自动展开 1 跳 **上游诱因** 与 **下游受阻** 节点。
2. **历史共现统计**：统计同主题相似历史记录中共同高频出现的跨模块节点，捕捉流程文档里未写明的“隐性耦合点”。
3. **本体 1 跳邻域扩散**：联动平台已有的 `OntologyResolveService`，把命中业务实体的 1 跳语义关系边注入影响链路，标注来源为 `本体邻域`。

### 3. 分类型风险评分与可打分的 7 段式输出协议

[arXiv:2608.23058](https://arxiv.org/pdf/2608.23058) 明确指出，真正的预测系统必须产出**可验证、可打分（scorable）的结构化输出**，而不是无法证伪的泛泛评论。`api/app/schemas/prediction.py` 用 Pydantic 强约束了 7 段式输出协议（`IssuePredictionResponse`）：

| 输出维度 | 核心字段 | 设计用意 |
| --- | --- | --- |
| **1. 预测结论** | `conclusion` | 2–3 句话交代时间窗、触发条件与复发趋势 |
| **2. 量化概率与风险** | `probability_score`、`probability_level`、`risk_level` | 输出 `0.05~0.95` 量化概率与五档/三档评级，直接对接 Brier Score 回测 |
| **3. 确定性统计依据** | `stats_summary` | 原样透传代码算出的命中数、30/90 天频次、趋势与未闭环数，杜绝数字幻觉 |
| **4. 影响范围与链路** | `impact_scope`、`affected_chains` | 按 `上游诱因 / 当前节点 / 下游受阻 / 关联共现 / 本体邻域` 分向标注 |
| **5. 潜在类似风险** | `potential_similar_risks`、`similar_issues` | 揭示同根因的连带隐患，并附可追溯的历史相似单明细表 |
| **6. 分角色自查清单** | `checklists`（`研发/运维`、`测试回归`、`一线业务/运营`） | 让不同角色拿到今天就能勾选执行的排障与止损动作 |
| **7. 假设与待验证项** | `assumptions`、`pending_verifications`、`trace` | 写清推理前提与“补齐哪条事实会翻转结论”，全链路 Trace 透明可审计 |

关键代码片段（分类型基线评分 + 优雅降级控制）：

```python
# api/app/services/issue_prediction_service.py（分类型基线概率计算）
@staticmethod
def _compute_baseline_risk(stats: IssueStatsResult) -> tuple[float, ProbabilityLevel, RiskLevel]:
    if not stats.index_available or stats.matched_count == 0:
        return 0.35, "中低", "中"

    score = 0.30
    score += 0.25 if stats.matched_count >= 20 else (0.18 if stats.matched_count >= 8 else (0.10 if stats.matched_count >= 3 else 0.0))
    score += 0.18 if stats.recent_30d_count >= 5 else (0.12 if stats.recent_30d_count >= 2 else (0.06 if stats.recent_90d_count >= 3 else 0.0))
    if stats.trend == "上升":
        score += 0.08
    elif stats.trend == "下降":
        score -= 0.08
    score += 0.12 if stats.unresolved_count >= 2 else (0.06 if stats.unresolved_count == 1 else 0.0)

    # 分类型修正：仅靠培训未做系统防呆的使用问题，或存在未闭环优化的研发缺陷，上调复发概率
    dom = stats.dominant_issue_type
    if dom == "使用问题":
        train_cnt = stats.by_action_suggestion.get("增强培训", 0) + stats.by_action_suggestion.get("无需处理", 0)
        if train_cnt >= max(2, stats.matched_count // 3):
            score += 0.07
    elif dom in ("上线问题", "优化问题") and stats.unresolved_count > 0:
        score += 0.06

    score = max(0.15, min(0.92, score))
    prob_level = IssuePredictionService._prob_to_level(score)
    risk_level: RiskLevel = "高" if (score >= 0.72 or (dom in ("上线问题", "优化问题") and stats.unresolved_count > 0 and score >= 0.58)) else ("中" if score >= 0.45 else "低")
    return score, prob_level, risk_level
```

**优雅降级红线**：预测引擎会先用上述确定性规则算出基线概率、风险等级和三角色清单，再调用 LLM 做语义归因与深度补充；一旦未配置模型 Key、网络超时或返回非法 JSON，接口绝不抛 500，自动无缝降级为确定性规则引擎并标记 `degraded: true`。

### 4. 安全写回 Wiki 与 MCP 协议开放

* **严守知识库只读红线**：预测属于推演型知识，必须经过人工复核才能进入正式知识库。通过 `POST /api/wiki/{project}/predict/save`，系统将预测报告以 `status: draft` 写入 `02-normalized/wiki/predictions/<日期>-<主题>-prediction.md`，YAML frontmatter 自动记录 `probability`、`risk_level`、`dominant_issue_type`，**绝不直接修改 `01-raw` 原始资料或 `04-wiki` 编译产物**。
* **暴露 MCP `issue_predict` 工具**：在 `mcp/server.py` 中注册了第 7 个标准工具 `issue_predict`（只读、纯标准库零外部依赖，HTTP 转发至 `/api/wiki/{project}/predict`）并同步完善了 `tool_help` 两级发现目录，外部编码 Agent 或运维助手可直接按需调用。

关键代码片段（MCP `issue_predict` 工具注册与转发）：

```python
# mcp/server.py（工具 Schema 与转发处理）
{
    "name": "issue_predict",
    "description": "基于结构化问题台账统计、业务上下游链路与本体邻域，预测生产问题复发概率、影响范围与分角色自查方向",
    "inputSchema": {
        "type": "object",
        "properties": {
            "project": {"type": "string", "description": "知识库项目名"},
            "question": {"type": "string", "description": "故障现象、异常节点或业务问题描述"},
            "answer": {"type": "string", "description": "可选：前置问答结果摘要，用于增强预测上下文"},
        },
        "required": ["project", "question"],
    },
}

# _call_tool 分发片段
if name == "issue_predict":
    project = arguments["project"]
    payload = {"question": arguments["question"], "answer": arguments.get("answer", "")}
    result = _http_json(f"/api/wiki/{project}/predict", payload, timeout=180)
    return {"content": [{"type": "text", "text": json.dumps(result, ensure_ascii=False, indent=2)}]}
```

### 5. 历史工单时间切分回测与事后回填闭环

开箱即用的预测规则与大模型普遍存在概率未校准的问题。`IssuePredictionEvalService` 补齐了完整的测量与校准闭环：

* **时间切分回测（`POST /api/wiki/{project}/predict/backtest`）**：
  * 选定切分日期 `cutoff_date`（默认取台账最新日期倒推 30 天），严格只用 `≤ cutoff_date` 的历史数据计算每个业务节点的复发预测概率 $p$，再用 `(cutoff_date, cutoff_date + horizon_days]` 内的真实工单检验是否发生（$y \in \{0, 1\}$），彻底杜绝未来数据泄露。
  * 计算核心恰当评分指标 **Brier Score** $\frac{1}{N}\sum(p_i - y_i)^2$（越接近 `0` 越准，`0.25` 相当于抛硬币；参考 [The Forecasting Machine](https://www.theforecastingmachine.com/blog/brier-score-calibration-forecast-accuracy)），同时输出常数基准 Brier、技能分 **BSS**（`> 0` 说明优于盲猜基准）、**Top-K 高风险节点命中率**、高风险准确率以及 5 档概率校准分桶。
* **预测草稿事后回填与防“预测反噬”**：
  * 生产环境中存在典型的“预测反噬（Feedback Loop）”——高风险预警触发团队提前修复导致事故未发生，若把这类案例按 `y = 0` 计入 Brier 惩罚，反而会误伤模型（[arXiv:2608.23058](https://arxiv.org/pdf/2608.23058)）。
  * 因此事后回填接口（`POST /api/wiki/{project}/predict/drafts/{filename}/outcome`）专门设计了三种结案状态：**`occurred`（已发生，计 `y=1`）**、**`not_occurred`（未发生，计 `y=0`）**、**`prevented`（已拦截规避，明确排除出 Brier 惩罚并保留复盘审计记录）**。

关键代码片段（Brier Score 技能分与防反噬计分）：

```python
# api/app/services/issue_prediction_eval_service.py（时间切分回测 & 防反噬计分）
mean_brier = sum(it.brier_score for it in items) / n
base_rate = sum(1.0 for it in items if it.actual_occurred) / n
baseline_brier = sum((base_rate - (1.0 if it.actual_occurred else 0.0)) ** 2 for it in items) / n
bss = (1.0 - mean_brier / baseline_brier) if baseline_brier > 1e-9 else 0.0

k_eff = min(top_k, n)
top_k_hit_rate = sum(1 for it in items[:k_eff] if it.actual_occurred) / k_eff

# 事后回填：仅对 occurred / not_occurred 计分，prevented（已拦截规避）不计入 Brier 惩罚
brier: float | None = None
if outcome == "occurred":
    brier = round((prob - 1.0) ** 2, 4)
elif outcome == "not_occurred":
    brier = round((prob - 0.0) ** 2, 4)
```

## 五、前端操作页实战指南：怎么用、起什么作用、适合哪些场景

为了不把主界面堆成“按钮墙”，预测与校准能力自然融入了两个已有页面——**问答页（`ChatPanel` + `PredictionCard`）**负责“按需触发预测与沉淀”，**评估页（`EvalPanel` + `PredictionEvalPanel`）**负责“回测与事后校准”。

### 1. 页面分区与核心控件速查

| 所在页面 | 核心控件 / 模块 | 后台接口 | 解决什么实际问题 |
| --- | --- | --- | --- |
| **问答页 · 回答操作栏** | **「预测分析 / 重新预测」**按钮 | `POST /api/wiki/{project}/predict` | 不拖慢普通问答；针对需要深挖风险的故障回答，一键触发下游预测节点 |
| **问答页 · 风险卡片** | **风险等级 / 复发概率 / 主导类型 Tag** + **4 项确定性统计指标条** | 同上 | 3 秒看清“是不是高频抬头、有没有未闭环积压、严重程度如何” |
| **问答页 · 风险卡片** | **关联链路彩色标签** + **分角色可勾选自查清单** + **相似历史单折叠表** | 同上 | 直观查看上下游传导路径，研发/测试/业务直接对着清单逐项打勾排查 |
| **问答页 · 风险卡片** | **「沉淀到 Wiki 草稿」**按钮 | `POST /api/wiki/{project}/predict/save` | 将高价值风险分析以 `draft` 安全写入 `02-normalized/wiki/predictions/` |
| **评估页 · 双 Tab 切换** | **「预测回测与校准（Brier Score）」**标签页 | `POST /predict/backtest`、`GET /predict/drafts` | 与「检索黄金集评估（Eval 2.0）」并列，统一承接测量与校准 |
| **评估页 · 回测区** | **切分日期 / 验证窗口 / Top-K 输入** + **「运行时间切分回测」** | `POST /predict/backtest` | 量化检验预测模型在历史工单上的排序命中率与概率校准偏差 |
| **评估页 · 草稿回填区** | **预测草稿表** + **「回填」弹窗（已发生 / 已拦截规避 / 未发生）** | `POST /predict/drafts/{filename}/outcome` | 追踪每一次预警的真实结局，积累闭环校准数据并避免预测反噬 |

### 2. 四个高频实战使用场景

* **场景一：一线突发故障，30 秒评估影响面与排障方向**
  1. 在问答页输入当前故障现象（例如“支付收款异常或三方支付失败”）获取常规检索回答。
  2. 点击回答右上角的 **「预测分析」** 按钮，查看下方展开的紫色风险卡片：扫一眼近 30/90 天频次、趋势与上游诱因/下游受阻标签，直接把对应的「研发/运维」「测试回归」「一线业务/运营」自查清单分发跟进。
* **场景二：将高频风险结论沉淀为团队防呆资产**
  1. 确认风险卡片中的影响链路与自查建议准确后，点击右上角 **「沉淀到 Wiki 草稿」**。
  2. 系统安全落盘到 `02-normalized/wiki/predictions/`（不影响线上只读目录），经负责人复核后在「数据维护」页点一次编译即可进入正式知识库。
* **场景三：周期性检验预测准不准（时间切分回测）**
  1. 进入 **评估 → 预测回测与校准（Brier Score）** 页签，保持默认 30 天验证窗口与 `Top-K = 10`，点击 **「运行时间切分回测」**。
  2. 查看 6 张汇总统计卡（Brier Score、基准 Brier、技能分 BSS、Top-10 命中率、高风险准确率）以及「概率校准分桶表」，一眼判断模型是“排序不准”还是“概率偏高/偏低”。
* **场景四：预警观察期结束后，完成事后回填闭环**
  1. 在评估页下方的「预测草稿事后验证回填」表中找到已沉淀的草稿，点击右侧 **「回填」**。
  2. 根据实际情况选择「已发生」「已拦截规避」或「未发生」并填写复盘备注，系统自动更新草稿 frontmatter 并刷新已结案 Brier Score。

## 六、真实台账实测数据与工程复盘

在包含 **1,573 条历史生产反馈（时间跨度 15 个月，覆盖 23 个核心业务节点）** 的真实项目上完成了全链路实测：

| 验证维度 | 实测结果 | 工程洞察 |
| --- | --- | --- |
| **结构化索引编译** | **1,573 / 1,573 条全量解析**（零丢失，未闭环积压 4 条） | 彻底绕开 512 KB 截断隐患，统计耗时毫秒级 |
| **单点高频故障预测**（支付收款异常） | 命中 **46 条**相似记录（近 30 天 14 条 / 近 90 天 26 条，趋势：**上升**） | 精确识别出上游合同签署诱因与下游结算/发货/退款受阻链路 |
| **30 天时间切分回测**（23 个业务节点） | **Top-10 高风险节点命中率 100.0%**，Brier Score **0.2139**（常数基准 0.1701） | **极其有价值的发现**：排序区分度极强（排前 10 的高危节点后 30 天全部复发），但 Brier 略高于常数基准，说明对低频长尾节点的先验概率给得偏高——这正是引入时间切分回测与校准分桶的意义所在 |
| **MCP 工具与降级验证** | `mcp/server.py` 暴露 **7 个工具**（含 `issue_predict`）；无 LLM Key 下规则引擎无缝降级 | 外部 Agent 与离线环境均可稳定调用，零 500 报错 |

### 两次关键工程复盘

1. **先做“排序有效”，再做“概率校准”**：实测中 Top-10 命中率达到 100%，说明特征排序已经抓住了核心高危节点；而 Brier Score 暴露出低频节点的预测概率偏保守（偏高）。接下来只需在回测面板的校准分桶指导下，对低频节点的基线先验做分段平滑（或引入 Platt / Isotonic 校准），就能把 Brier Score 压到明显低于常数基准。
2. **预测节点必须与普通问答解耦**：不把预测逻辑硬塞进每次普通问答，而是作为“按需触发的下游节点”，既保住了日常检索的低延迟与低 Token 成本，又让复杂故障拥有完整的统计、链路、自查与沉淀能力。

## 写在最后

把知识库从“能搜历史”推进到“能预测风险”，核心从来不是堆砌更花哨的 Prompt，而是**尊重确定性计算、显式拓扑、结构化契约与事后校准这四条工程铁律**。

当每一次故障查询都能顺手算清近 30 天趋势、拉出上下游受阻链路、给出三角色自查清单，并且每一次预警都能在观察期结束后被 Brier Score 诚实地打分复盘——团队的历史故障台账，才真正从沉睡的 Excel 表格，变成了会持续进化的风险免疫系统。

---


`#AI-Agent` `#LLM预测` `#生产问题治理` `#知识库架构` `#GraphRAG` `#BrierScore` `#AIOps` `#影响面分析` `#MCP` `#大模型工程实践`
