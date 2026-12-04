# DevFlow AI 分析模型说明 v1.0

> 文档编号：DEVFLOW-AM-001　版本：v1.0　更新：2026-12-04
> 源文件目录：`models/`（PlantUML，`.puml`）　渲染图：`docs/images/`
> 配套：`docs/DevFlow-AI-用例规格说明.md`（17 个用例）／`docs/DevFlow-AI-需求追溯矩阵.md`（需求↔用例↔模型）

## 0. 三张图的分工（一句话版）

| 图 | 回答什么问题 | 本项目的对象 |
| --- | --- | --- |
| 类图 | 系统里**有什么** | 研发数据、会话、智能体与工作流、证据、写操作与审计 |
| 状态图 | 一个对象**怎么变** | 动作草稿 ActionDraft、工作流运行 WorkflowRun |
| 顺序图 | 谁和谁**怎么配合** | 17 个用例全覆盖（UC-01 ～ UC-17，一用例一图） |

**边界约定**：本层只画到"能指导设计"为止——分几个模块、数据放哪、谁调用谁。数据库字段类型、函数签名属于构件设计（第 14 章），此处不展开。

## 1. 类图

![类图](images/类图.png)

**包划分与职责**

| 包 | 职责 | 主要类 |
| --- | --- | --- |
| 研发数据（来自 GitHub） | 描述被分析的客观对象 | 仓库Repo、Issue、PullRequest、CIRun、代码改动Diff |
| 协作会话 | 人与平台的交互过程 | 会话ChatSession、消息ChatMessage |
| 智能体与工作流 | 分析能力与其编排 | 智能体Agent（抽象）+ Issue/PRReview/CIDebug/Planner/Observer/Synthesis、WorkflowRun、TaskRun、AgentRun、ToolCall |
| 证据与知识 | 可追溯的依据 | 证据引用Evidence、知识块KnowledgeChunk、记忆Memory |
| 写操作与审计 | 安全边界 | 动作草稿ActionDraft、审计记录AuditLog |

**容易画错的两处，本项目如何避免**

1. *把形容词画成类*：「高风险 PR」「已确认的草稿」都是**状态/属性**，不是类。类图里只有 `ActionDraft.status`、`PullRequest.reviewResult`，没有「高风险PR」这个类。
2. *多重性乱标*：`仓库Repo 1 — 0..* Issue`（一个仓库多个 Issue）、`PullRequest 1 — 1..* 代码改动Diff`、`ChatSession 1 — 1..* ChatMessage`、`WorkflowRun 1 — 1..* TaskRun`；`ActionDraft 1 — 1..* AuditLog`（同一草稿可有多条审计事件：提出、确认、执行、失败）。没有出现「1 对 1 通吃」的情况。

**覆盖检查（对 17 个用例逐个点名）**

| 用例 | 类图里能找到的类 |
| --- | --- |
| UC-01、UC-02 | Repo、Issue、PullRequest、CIRun、KnowledgeChunk |
| UC-03、UC-04 | Repo、Issue、PullRequest、CIRun |
| UC-05 | Issue、IssueAgent、AgentRun、Evidence |
| UC-06、UC-07 | PullRequest、Diff、PRReviewAgent、SynthesisAgent、Evidence |
| UC-08 | CIRun、CIDebugAgent |
| UC-09 | ChatSession、ChatMessage、KnowledgeChunk、Evidence、ConversationAgent |
| UC-10 | ActionDraft、AuditLog |
| UC-11 | PullRequest、CIRun、Evidence、SynthesisAgent |
| UC-12 | Memory、Evidence |
| UC-13 | ToolCall、Agent |
| UC-14 | WorkflowRun、TaskRun、PlannerAgent |
| UC-15 | KnowledgeChunk、ActionDraft |
| UC-16 | AgentRun、ToolCall、ObserverAgent |
| UC-17 | AgentRun、ToolCall（三级运行记录） |

结论：**17/17 个用例都能在类图上找到承载数据的类**，无「有用例无类」的漏网。

## 2. 状态图

### 2.1 动作草稿 ActionDraft（写操作的生命周期）

![状态图-ActionDraft](images/状态图-ActionDraft.png)

| 状态 | 含义 |
| --- | --- |
| 待确认 | 智能体已产出草稿，等人看 |
| 已批准 | 人点了确认且权限校验通过，尚未调用 |
| 执行中 | 正在调用 GitHub 写接口 |
| 已执行 | GitHub 返回 2xx，审计已落库 |
| 执行失败 | 4xx/5xx/网络中断，草稿原文保留 |
| 已驳回 | 人不同意，或重试后仍失败 |
| 已过期 | 超过 24h 未被处理 |

**异常路径覆盖**（讲义要求"专挑失败场景"）：

- 支付失败类比 → **执行失败**：保留 payload，支持人工重试；重试仍有次数上限，耗尽转「已驳回」。
- 断网类比 → **执行中 → 执行失败（网络中断）**：不假设成功、不自动重试，提示去 GitHub 核对实际状态。
- 超时无人处理 → **已过期**：草稿作废，需重新生成，避免陈旧权限下的误执行。

**自检口诀**：每个状态有进有出（待确认有 4 条出路、已批准有 1 条、执行中 2 条、执行失败 2 条）、初态一个（智能体生成草稿）、终态明确（已执行 / 已驳回 / 已过期）。

**不变式**（写在图里的注释）：*没有「已批准」状态，就不存在任何写调用；所有离开「待确认」的分支都必须写 AuditLog。*

### 2.2 工作流运行 WorkflowRun

![状态图-WorkflowRun](images/状态图-WorkflowRun.png)

| 状态 | 含义 |
| --- | --- |
| 排队 | 已创建，等资源 |
| 规划中 | Planner 生成任务 DAG |
| 执行中 | 按依赖并行跑任务 |
| 汇总中 | Synthesis 合并结论、查证据缺口 |
| 已完成 | 正常结束 |
| 已完成（降级） | 部分任务失败或超时，但仍给阶段性结论 |
| 已失败 | 计划无效且重规划失败，或编排崩溃 |

异常路径：计划无效 → 有限重规划（≤1 次）→ 仍无效则**已失败**；单任务失败 → 跳过并记缺口，主流程继续；整体超时 120s → **已完成（降级）**，标明中止位置。没有「孤岛状态」，也没有「停在执行中出不来」的情况。

## 3. 顺序图

**17 个用例，一用例一张顺序图，共 17 张。** 每张图标题里都写死了对应用例编号，拿到任意一张都能报出"它对应哪个用例"。

| 图 | 对应用例 | 关键分支 | 源文件 |
| --- | --- | --- | --- |
| 顺序图-UC01 | UC-01 接入仓库 | 凭据无效 / 仓库不可见 → 不落库 | `models/sequence-uc01-repo-onboard.puml` |
| 顺序图-UC02 | UC-02 同步仓库数据 | 限流超时 → 退避重试、记缺口可续跑 | `models/sequence-uc02-repo-sync.puml` |
| 顺序图-UC03 | UC-03 查看仓库健康总览 | 尚无同步数据 → 空态引导 | `models/sequence-uc03-repo-health.puml` |
| 顺序图-UC04 | UC-04 按条件查看待处理项 | 条件非法 → 400 指出哪一项；空结果回显条件 | `models/sequence-uc04-repo-filter.puml` |
| 顺序图-UC05 | UC-05 对 Issue 做智能分诊 | RAG 召回为空 → 标「无仓库依据」 | `models/sequence-uc05-issue-triage.puml` |
| 顺序图-UC06 | UC-06 生成 PR 合入建议 | CI 查询超时 → 先出不依赖 CI 的结论 | `models/sequence-uc06-pr-review.puml` |
| 顺序图-UC07 | UC-07 查看 PR 改动范围 | 改动过大被截断 → 摘要 + 跳 GitHub 看全文 | `models/sequence-uc07-pr-diff.puml` |
| 顺序图-UC08 | UC-08 定位 CI 失败步骤 | 日志被截断 → 只给可确认步骤 | `models/sequence-uc08-ci-debug.puml` |
| 顺序图-UC09 | UC-09 查询仓库规范并核对出处 | 空召回诊断、引用覆盖率校验 | `models/sequence-uc09-rag-qa.puml` |
| 顺序图-UC10 | UC-10 预览并确认写操作草稿 | 权限不足、GitHub 2xx/4xx | `models/sequence-uc10-draft-confirm.puml` |
| 顺序图-UC11 | UC-11 汇总发布风险与分歧 | 两个 Agent 结论冲突 → 标「分歧」并列证据 | `models/sequence-uc11-release-risk.puml` |
| 顺序图-UC12 | UC-12 管理跨会话经验 | 低置信度停在 pending；撤销即从索引移除 | `models/sequence-uc12-memory-admin.puml` |
| 顺序图-UC13 | UC-13 接入外部工具 | MCP Server 不可达 → 标 unavailable 不暴露 | `models/sequence-uc13-mcp-tools.puml` |
| 顺序图-UC14 | UC-14 配置并执行可复用流程 | 计划非法拒执行；单任务失败跳过记缺口；超 120s 给阶段性结论 | `models/sequence-uc14-workflow-run.puml` |
| 顺序图-UC15 | UC-15 生成并沉淀研发周报 | 数据不全 → 标注缺口不臆测原因 | `models/sequence-uc15-weekly-report.puml` |
| 顺序图-UC16 | UC-16 执行平台回归评测 | 低于门槛 → 失败项定位 + 阻断发布建议 | `models/sequence-uc16-eval.puml` |
| 顺序图-UC17 | UC-17 部署和维护平台 | 健康检查失败 → 回滚上一版本镜像 | `models/sequence-uc17-deploy.puml` |

核心链路的图（UC-05、UC-10）直接嵌在下面，其余 15 张见 `docs/images/` 目录。

![顺序图-UC05](images/顺序图-UC05-Issue分诊.png)

![顺序图-UC10](images/顺序图-UC10-草稿确认.png)

**两个常见错误的规避**

1. *把数据库画成发起消息的一方*：所有图里 PostgreSQL/Milvus 只有实线入、虚线回，从不主动发消息；UC-06 图内还专门写了注释「数据库只被调用，不主动发起」。
2. *返回消息漏画*：每个调用箭头都有对应的虚线返回（含失败分支的返回）。
3. *报不出对应用例*：每张图 `title` 就是「顺序图 · UC-xx 用例名」，源文件名也带 UC 编号，二者不会对错。

## 4. 模型源文件与再生成

所有图由 `models/*.puml` 生成，图是产物、源文件是真相：

```bash
# 方式一：本地装 PlantUML（需 Java）
plantuml -tpng models/*.puml -o ../docs/images

# 方式二：在线渲染（无需 Java）
curl -X POST -H "Content-Type: text/plain" -H "User-Agent: devflow-ai" \
     --data-binary @models/use-case.puml https://kroki.io/plantuml/png -o docs/images/用例图.png
```

或者直接用 VS Code 的 PlantUML 插件预览 / 导出。图与源文件的对应关系见 `models/README.md`。

## 5. 本次建模的取舍

| 取舍 | 理由 |
| --- | --- |
| 只出 2 张状态图（ActionDraft、WorkflowRun） | 这两类对象状态最多、最影响安全与可用性；Issue/PR 的状态归 GitHub 所有，平台只镜像，不必自建状态机 |
| 顺序图给足 17 张（一用例一图） | 讲义要求「顺序图与用例一一对应」，宁可每张短一点，也不留"某个用例没有图"的窟窿；配置与运维类用例（UC-13～17）同样画，答辩时才不会被指着用例清单问"这条的图呢" |
| 类图不画字段类型细节 | 属于构件设计（第 14 章），分析阶段画到「数据放哪」即止 |
| 未画活动图/部署图 | 本层讲义只要求三张图；部署结构在 SRS 第 2.3 节与设计文档第 16 章描述 |
