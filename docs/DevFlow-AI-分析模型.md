# DevFlow AI 分析模型说明 v1.0

> 文档编号：DEVFLOW-AM-001　版本：v1.0　更新：2026-12-04
> 源文件目录：`models/`（PlantUML，`.puml`）　渲染图：`docs/images/`
> 配套：`docs/DevFlow-AI-用例规格说明.md`（17 个用例）／`docs/DevFlow-AI-需求追溯矩阵.md`（需求↔用例↔模型）

## 0. 三张图的分工（一句话版）

| 图 | 回答什么问题 | 本项目的对象 |
| --- | --- | --- |
| 类图 | 系统里**有什么** | 研发数据、会话、智能体与工作流、证据、写操作与审计 |
| 状态图 | 一个对象**怎么变** | 动作草稿 ActionDraft、工作流运行 WorkflowRun |
| 顺序图 | 谁和谁**怎么配合** | UC-05 / 06 / 08 / 09 / 10 五条主链路 |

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

五张顺序图，每张都在标题里报出对应用例，且都对上了用例规格说明。

| 图 | 对应用例 | 关键分支 | 源文件 |
| --- | --- | --- | --- |
| 顺序图-UC05 | UC-05 对 Issue 做智能分诊 | RAG 召回为空 → 标「无仓库依据」 | `models/sequence-uc05-issue-triage.puml` |
| 顺序图-UC06 | UC-06 生成 PR 合入建议 | CI 查询超时 → 先出不依赖 CI 的结论 | `models/sequence-uc06-pr-review.puml` |
| 顺序图-UC08 | UC-08 定位 CI 失败步骤 | 日志被截断 → 只给可确认步骤 | `models/sequence-uc08-ci-debug.puml` |
| 顺序图-UC09 | UC-09 查询仓库规范并核对出处 | 空召回诊断、引用覆盖率校验 | `models/sequence-uc09-rag-qa.puml` |
| 顺序图-UC10 | UC-10 预览并确认写操作草稿 | 权限不足、GitHub 2xx/4xx | `models/sequence-uc10-draft-confirm.puml` |

![顺序图-UC05](images/顺序图-UC05-Issue分诊.png)

![顺序图-UC10](images/顺序图-UC10-草稿确认.png)

> 其余三张见 `docs/images/` 目录（UC-06 / UC-08 / UC-09）。

**两个常见错误的规避**

1. *把数据库画成发起消息的一方*：所有图里 PostgreSQL/Milvus 只有实线入、虚线回，从不主动发消息；UC-06 图内还专门写了注释「数据库只被调用，不主动发起」。
2. *返回消息漏画*：每个调用箭头都有对应的虚线返回（含失败分支的返回）。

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
| 只出 5 张顺序图 | 对应 5 条核心链路；UC-13/14/15/16/17 属配置与运维，用类图 + 状态图即可说明 |
| 类图不画字段类型细节 | 属于构件设计（第 14 章），分析阶段画到「数据放哪」即止 |
| 未画活动图/部署图 | 本层讲义只要求三张图；部署结构在 SRS 第 2.3 节与设计文档第 16 章描述 |
