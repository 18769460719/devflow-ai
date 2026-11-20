# DevFlow AI 多智能体研发协作平台 · 项目设计文档

> 版本：v1.0　|　文档状态：设计评审稿　|　适用范围：后端 / Agent / 前端 / 测试 / 运维
关键词：多智能体、RAG、Tool Calling、LangGraph、MCP、人工确认、Agent Eval

***

## 目录

1. [项目背景与目标](#1-%E9%A1%B9%E7%9B%AE%E8%83%8C%E6%99%AF%E4%B8%8E%E7%9B%AE%E6%A0%87)
2. [需求分析](#2-%E9%9C%80%E6%B1%82%E5%88%86%E6%9E%90)
3. [总体架构设计](#3-%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1)
4. [智能体（Agent）设计](#4-%E6%99%BA%E8%83%BD%E4%BD%93agent%E8%AE%BE%E8%AE%A1)
5. [多 Agent 工作流设计](#5-%E5%A4%9A-agent-%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%AE%BE%E8%AE%A1)
6. [RAG 知识检索设计](#6-rag-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2%E8%AE%BE%E8%AE%A1)
7. [上下文与长期记忆设计](#7-%E4%B8%8A%E4%B8%8B%E6%96%87%E4%B8%8E%E9%95%BF%E6%9C%9F%E8%AE%B0%E5%BF%86%E8%AE%BE%E8%AE%A1)
8. [工具、MCP 与 Skill 设计](#8-%E5%B7%A5%E5%85%B7mcp-%E4%B8%8E-skill-%E8%AE%BE%E8%AE%A1)
9. [数据模型设计](#9-%E6%95%B0%E6%8D%AE%E6%A8%A1%E5%9E%8B%E8%AE%BE%E8%AE%A1)
10. [API 接口设计](#10-api-%E6%8E%A5%E5%8F%A3%E8%AE%BE%E8%AE%A1)
11. [安全与人工确认设计](#11-%E5%AE%89%E5%85%A8%E4%B8%8E%E4%BA%BA%E5%B7%A5%E7%A1%AE%E8%AE%A4%E8%AE%BE%E8%AE%A1)
12. [可观测性设计](#12-%E5%8F%AF%E8%A7%82%E6%B5%8B%E6%80%A7%E8%AE%BE%E8%AE%A1)
13. [评测体系（Agent Eval）](#13-%E8%AF%84%E6%B5%8B%E4%BD%93%E7%B3%BBagent-eval)
14. [前端设计](#14-%E5%89%8D%E7%AB%AF%E8%AE%BE%E8%AE%A1)
15. [技术选型](#15-%E6%8A%80%E6%9C%AF%E9%80%89%E5%9E%8B)
16. [部署架构](#16-%E9%83%A8%E7%BD%B2%E6%9E%B6%E6%9E%84)
17. [工程目录结构](#17-%E5%B7%A5%E7%A8%8B%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
18. [开发里程碑与排期](#18-%E5%BC%80%E5%8F%91%E9%87%8C%E7%A8%8B%E7%A2%91%E4%B8%8E%E6%8E%92%E6%9C%9F)
19. [关键设计取舍与风险](#19-%E5%85%B3%E9%94%AE%E8%AE%BE%E8%AE%A1%E5%8F%96%E8%88%8D%E4%B8%8E%E9%A3%8E%E9%99%A9)

***

## 1. 项目背景与目标

### 1.1 背景

在团队研发协作中，判断一次改动能否合入、一次 CI 失败如何修复，往往需要反复在多个系统之间切换：

- **Issue**：需求背景、验收标准、讨论结论；
- **PR**：代码改动、Review 评论、合并状态；
- **CI**：构建/测试/扫描结果与失败日志；
- **代码仓库**：当前实现、调用关系；
- **知识库**：设计文档、接口规范、运维手册。

这些信息分散形成「信息孤岛」，资深工程师被迫充当「人肉路由器」：逐处查找、筛选甄别、拼接理解，耗时长、易遗漏、难追溯。直接把材料喂给通用大模型，则面临**上下文超限、缺少证据、结论不可追溯**的问题。

### 1.2 项目定位

DevFlow AI 是一个面向 GitHub 研发协作全链路的**多智能体研发协作助手**。它通过统一数据底座接入研发数据，基于 RAG 检索真实证据，由 Agent 自主调用工具完成分析，并将带依据的建议交给工程师做最终决策。

**核心原则：助手，而非替代者。** 系统负责「先定位 → 再取证 → 做判断 → 留痕迹」，人负责最终决策；所有写操作默认只生成草稿，经人工确认后才执行。

### 1.3 项目目标

| 维度 | 目标 | 可衡量指标 |
| --- | --- | --- |
| 效率 | 自动完成上下文收集与第一轮分析 | 单次 PR 审查证据准备耗时下降 ≥ 60% |
| 可信 | 结论基于真实证据且可追溯 | 回答引用覆盖率 ≥ 95%，无证据结论占比 ≤ 2% |
| 安全 | 写操作零擅自执行 | 写操作 100% 经过 ActionDraft + 人工确认 |
| 协同 | 复杂问题由多 Agent 分工完成 | 支持任务并行、依赖调度、冲突检测 |
| 可验证 | 改动可回归、效果可量化 | 固定评测集 + RAGAS + 硬规则，每次发版复测 |
| 可扩展 | 外部工具与流程可插拔 | MCP 接入新工具无需改动核心编排 |

### 1.4 范围边界

**在范围内：** Issue 分诊、PR 风险审查、CI 排障、仓库健康全景、研发知识问答、多 Agent 协同决策、长时记忆、自动周报、安全草稿。

**不在范围内（本期）：** 直接修改业务代码、自动合并 PR、自动部署、代码仓库的写操作自动化、非 GitHub 源（GitLab/Jira）的深度集成（仅预留适配层）。

***

## 2. 需求分析

### 2.1 典型用户故事

- 作为**开发者**，我希望选中一个仓库后提问「这个 PR 能不能合」，系统能自动汇总代码改动、关联 Issue、CI 结果和 Review 意见，给出带引用的合入建议。
- 作为**新人**，我希望对不熟悉的项目提问，系统能先检索项目文档和历史讨论，避免我凭空猜测。
- 作为 **Tech Lead**，我希望在版本发布前一键检查未解决 Issue、待合并 PR 和失败 CI，得到「可发布/不可发布」的综合结论与待确认项。
- 作为**值班工程师**，我希望 CI 失败时系统自动定位根因、提取关键错误块并给出修复步骤。
- 作为**团队成员**，我希望系统自动生成周报并回写知识库，把历史产出变成可检索资产。

### 2.2 功能需求（八大核心能力）

| 编号 | 能力 | 功能描述 | 处理方式 |
| --- | --- | --- | --- |
| F1 | 仓库健康全景 Repo Health | 同步仓库状态，生成 Issues/PRs/CI 健康摘要 | 工具 + 数据同步 |
| F2 | Issue 智能分诊 | 分类、优先级、复杂度、推荐负责人、提取行动项 | IssueAgent |
| F3 | PR 风险审查 | 理解代码变更，识别 Auth/Security 高风险路径，给出合入/暂缓建议 | PRReviewAgent |
| F4 | CI 智能排障 | 定位失败根因、提取关键错误块、给出修复步骤 | CIDebugAgent |
| F5 | 多 Agent 协同决策 | Planner/专用 Agent/Observer/Synthesis 分工给出综合结论 | Workflow |
| F6 | 长对话与记忆 | 长上下文理解、关键信息沉淀、跨会话记忆 | Memory |
| F7 | 自动周报与沉淀 | 汇总一周研发活动生成周报并回写知识库 | Report + RAG |
| F8 | 安全草稿机制 | 写操作只生成草稿，人工确认后执行 | ActionDraft |

### 2.3 非功能需求

- **性能**：普通问答首 token 延迟 ≤ 2s（SSE 流式）；多 Agent 工作流 P95 完成时间 ≤ 90s。
- **可用性**：核心服务可用性 ≥ 99.5%；单工具故障不导致整体崩溃（错误隔离 + 降级）。
- **可扩展性**：工具、Agent、数据源均插件化；水平扩展无状态应用服务层。
- **多租户隔离**：按仓库（repo）隔离检索范围、记忆与数据；用户级权限控制。
- **可观测**：全链路 Trace，保留 AgentRun / WorkflowRun / TaskRun 三级运行记录。
- **可移植**：Docker Compose 一键起停，模型通过 OpenAI 兼容接口接入，可替换。
- **合规**：敏感 Token 加密存储，审计日志不可篡改。

### 2.4 数据分流原则（关键设计约束）

不同时效与可信度的数据走不同通道，避免「用过期文档解释当前代码、用历史讨论判断最新状态」：

| 数据类型 | 来源通道 | 理由 |
| --- | --- | --- |
| 当前代码 | Workspace 工具 + Git 工作区（实时） | 必须反映当前分支真实实现 |
| Issue/PR/CI 状态 | PostgreSQL 同步表 / GitHub API（近实时） | 状态频繁变化，需权威来源 |
| 历史文档/讨论/规范 | RAG（Milvus + 关键词） | 相对稳定，适合语义检索 |
| 跨会话经验 | Memory（经人工批准） | 需确认后才能长期复用 |

***

## 3. 总体架构设计

### 3.1 五层架构

系统采用 **Python Agent 后端 + Next.js 前端**，自上而下分为五层：

```
flowchart TB
    subgraph L1["① 用户层"]
        U1["Workspace 工作区"]
        U2["RAG 管理"]
        U3["Evals 评测"]
    end
    subgraph L2["② 应用服务层"]
        A1["FastAPI 路由/校验"]
        A2["SSE 流式推送"]
        A3["会话管理"]
    end
    subgraph L3["③ 智能协作层"]
        C1["ChatAgent 对话代理"]
        C2["专用 Agent<br/>Issue/PR/CI"]
        C3["多 Agent 工作流<br/>Planner/Orchestrator/Observer/Synthesis"]
    end
    subgraph L4["④ 知识与工具层"]
        K1["RAG 检索"]
        K2["Memory 记忆"]
        K3["GitHub 工具"]
        K4["Workspace 代码工具"]
        K5["MCP / Skill Runtime"]
    end
    subgraph L5["⑤ 数据基础层"]
        D1[("PostgreSQL")]
        D2[("Milvus 向量库")]
        D3["Git 工作区"]
    end
    L1 --> L2 --> L3 --> L4 --> L5
    L5 -. 证据/结果回流 .-> L4 -.-> L3 -.-> L2 -.-> L1
```

- **用户层**：选择仓库与会话，提交问题，管理知识库与评测。
- **应用服务层**：FastAPI 校验请求、确定仓库与会话范围，通过 SSE 持续推送执行进度。
- **智能协作层**：ChatAgent 选择工具；复杂任务由 Planner 拆任务、Orchestrator 调度、Observer 检查证据缺口与冲突、Synthesis 汇总结论。
- **知识与工具层**：GitHub 工具读研发信息，Workspace 工具搜代码，RAG 检索历史资料，Memory 提供已确认经验，MCP/Skill 扩展能力。
- **数据基础层**：PostgreSQL 存结构化数据与运行记录，Milvus 存向量索引，Git 工作区提供对应版本代码。

### 3.2 一次请求的全局链路

```
sequenceDiagram
    autonumber
    participant U as 用户(前端)
    participant API as FastAPI Chat API
    participant CA as ContextAssembler
    participant Conv as ConversationAgent
    participant T as 工具集
    participant WF as 多Agent工作流
    participant DB as 数据层

    U->>API: POST /api/chat/stream (repo_id, question)
    API->>CA: 组装上下文
    CA->>DB: 仓库信息 + 历史对话 + 记忆 + 证据
    DB-->>CA: 上下文包
    CA-->>Conv: 结构化上下文
    Conv->>Conv: 判断是否需要调用工具
    alt 简单查询
        Conv->>T: 调用单一工具(健康/检索/Issue/PR/CI)
        T-->>Conv: 工具结果
    else 复杂综合判断
        Conv->>WF: workflow_run
        WF->>WF: Planner 拆任务
        par 并行任务
            WF->>T: Issue 分析
        and
            WF->>T: PR Review
        and
            WF->>T: CI Debug
        end
        T-->>WF: 各 Agent 结果
        WF->>WF: Observer 检查证据/冲突
        WF->>WF: Synthesis 汇总结论
        WF-->>Conv: 综合结论 + 待确认项
    end
    Conv-->>API: 结论 + 依据 + 下一步
    API-->>U: SSE 流式输出
    Conv->>DB: 保存 AgentRun/会话/工具记录
    Note over Conv,DB: 可复用经验进入候选区，人工批准后入 Memory
```

链路概括：**用户提问 → 组装上下文 → Agent 调工具 → 按需协作分析 → 返回答案并保留记录。**

### 3.3 架构设计原则

1. **分层解耦**：上层交互、中层调度、下层工具与数据，依赖单向向下。
2. **无状态应用 + 外置状态**：API 与 Agent 执行节点无状态，状态落 PostgreSQL，支持水平扩展。
3. **证据优先**：任何结论必须绑定可追溯证据，无证据则显式标注并进入补查。
4. **人机分界**：模型只提出「建议/草稿」，系统校验执行条件，人做最终决策。
5. **失败隔离**：工具错误、任务失败被捕获并隔离，不产生无限循环与级联失败。

***

## 4. 智能体（Agent）设计

### 4.1 Agent 分类

| Agent | 职责 | 输入 | 输出（Pydantic） |
| --- | --- | --- | --- |
| ConversationAgent (ChatAgent) | 意图理解、工具选择、Agent Loop 主控 | 用户问题 + 上下文 | 工具调用 / 最终回答 |
| IssueAgent | 分类、优先级、复杂度、负责人、行动项 | Issue 正文 + 关联上下文 | `IssueTriage` |
| PRReviewAgent | 代码变更风险分析、合入建议 | Diff + 关联 Issue/CI/Review | `PRReviewResult` |
| CIDebugAgent | 失败日志根因定位、修复步骤 | CI 日志 + 代码上下文 | `CIDebugResult` |
| PlannerAgent | 复杂任务拆解、依赖定义 | 综合问题 | `TaskPlan` |
| ObserverAgent | 证据缺口、结论冲突、安全门禁 | 各 Agent 输出 | `Observation` |
| SynthesisAgent | 汇总工程结论与待确认项 | 全部子结论 | `SynthesisReport` |

### 4.2 Agent Loop（执行闭环）

ChatAgent 基于**原生 Tool Calling** 驱动，循环执行「思考 → 工具调用 → 观察结果 → 再思考」，并设置明确停止条件：

```
flowchart LR
    S0[接收用户问题] --> S1[LLM 决策]
    S1 -->|需要工具| S2[选择并调用工具]
    S2 --> S3{工具执行}
    S3 -->|成功| S4[观察结果]
    S3 -->|异常| S5[错误处理/降级]
    S5 --> S1
    S4 --> S6{是否足够回答}
    S6 -->|否, 步数未超限| S1
    S6 -->|是| S7[生成带引用回答]
    S1 -->|无需工具| S7
```

**执行约束：**

- `max_steps`（默认 10）：超过即强制停止并返回当前进展；
- 重复调用检测：相同工具 + 相同参数连续调用计入熔断；
- 工具错误标准化：统一 `ToolError`，由 Loop 决定重试（最多 2 次）或换路；
- 停止条件：得到最终答案 / 步数耗尽 / 触发安全门禁 / 不可恢复错误。

### 4.3 统一输出结构（Pydantic 示例）

```python
from pydantic import BaseModel, Field
from typing import Literal

class Evidence(BaseModel):
    source: Literal["github", "code", "rag", "ci", "memory"]
    reference: str = Field(description="可定位的引用：文件路径/URL/文档ID")
    snippet: str = Field(description="证据原文片段")

class PRReviewResult(BaseModel):
    pr_id: int
    decision: Literal["approve", "request_changes", "hold"]
    risk_level: Literal["low", "medium", "high"]
    risks: list[str]
    evidences: list[Evidence]
    suggested_actions: list[str]
    confidence: float = Field(ge=0.0, le=1.0)
```

每个专用 Agent 独立设计 **Prompt + 输入证据 + Pydantic 输出结构**，便于单独验证、灰度与替换。

***

## 5. 多 Agent 工作流设计

### 5.1 角色与协作模型

以「版本发布检查 / PR 能否合入」为例，工作流包含四类角色：

- **Planner**：把目标拆成有依赖关系的任务 DAG；
- **Orchestrator**：按依赖调度，可独立任务并行，失败任务跳过其下游；
- **Observer**：检查证据缺口、结论冲突、安全门禁，发出补查提醒；
- **Synthesis**：在证据齐备后汇总统一工程结论。

### 5.2 工作流状态机（LangGraph）

```
stateDiagram-v2
    [*] --> PLANNING
    PLANNING --> AWAIT_CONFIRM: 生成计划
    AWAIT_CONFIRM --> EXECUTING: 人工确认
    AWAIT_CONFIRM --> [*]: 取消
    EXECUTING --> TASK_RUN: 调度任务(可并行)
    TASK_RUN --> OBSERVING: 子任务完成
    OBSERVING --> REPLANNING: 证据缺口/冲突
    OBSERVING --> SYNTHESIS: 证据充分
    REPLANNING --> EXECUTING: 重规划次数未超限
    REPLANNING --> SYNTHESIS: 达到上限(标注缺口)
    SYNTHESIS --> DRAFT: 含写操作
    SYNTHESIS --> DONE: 仅分析
    DRAFT --> DONE: 人工确认/驳回
    DONE --> [*]
```

### 5.3 调度规则

1. **依赖与并行**：任务以 DAG 描述，入度为 0 的任务并行执行；依赖任务失败则跳过下游并标记。
2. **有限重规划**：`max_replan = 2`，Observer 触发的补查最多两轮，避免工作流空转。
3. **冲突处理**：多个 Agent 结论冲突时，不强行合并，而是列出冲突点、各自证据与置信度，交 Synthesis 标注、人工裁决。
4. **预算控制**：工作流整体受 Token 预算与超时约束（默认 120s），超时输出阶段性结论。
5. **计划确认**：默认先产出计划并经用户确认再执行（可配置为自动执行只读流程）。

### 5.4 任务 DAG 示例（PR 合入就绪检查）

```
flowchart TD
    P[Planner: 生成检查计划] --> T1[任务1: 仓库健康状态]
    P --> T2[任务2: PR Diff 风险分析]
    P --> T3[任务3: 关联 Issue 验收核对]
    P --> T4[任务4: CI 结果检查]
    T1 --> O[Observer: 证据/冲突/安全检查]
    T2 --> O
    T3 --> O
    T4 --> O
    O -->|缺口| RP[补查/重规划 ≤2次]
    RP --> T2
    O -->|充分| S[Synthesis: 合入建议]
    S --> R[输出: 结论+证据+待确认项]
```

***

## 6. RAG 知识检索设计

### 6.1 整体链路

```
flowchart LR
    A[文档/讨论/规范] --> B[解析与清洗]
    B --> C[结构感知切分]
    C --> D[Embedding 向量化]
    D --> E[(Milvus 向量索引)]
    C --> F[(PG 全文/关键词索引)]
    Q[用户问题] --> G[Query 改写]
    G --> H1[向量召回]
    G --> H2[关键词召回 BM25]
    H1 --> I[RRF 融合]
    H2 --> I
    I --> J[Rerank 重排]
    J --> K[上下文装配 + 引用]
    K --> L[LLM 生成]
```

### 6.2 关键设计

- **结构感知切分**：按标题层级、代码块、列表等文档结构切分，保留父子上下文与元数据（来源、版本、时间、仓库），避免语义被截断。
- **混合召回**：向量（语义）+ BM25（关键词）双路召回，兼顾模糊语义与精确符号（如函数名、错误码）。
- **RRF 融合**：使用 Reciprocal Rank Fusion 合并两路排名，对分数尺度不敏感、鲁棒性强：

[
score(d) = \\sum\_{i=1}^{n} \\frac{1}{k + rank_i(d)},\\quad k=60
]

- **Rerank 重排**：用 Cross-Encoder 对 Top-N 候选精排，取 Top-K 进入上下文。
- **引用与隔离**：回答保留证据引用（文档 ID + 锚点），检索按 `repo_id` 过滤，杜绝跨仓库串数据。
- **空召回诊断**：召回为空或低分时，触发召回测试，分别检查切分、过滤条件、Embedding 与排序，输出可定位的问题。

### 6.3 数据准入判断

| 数据 | 是否进 RAG | 说明 |
| --- | --- | --- |
| 设计文档、接口规范、手册 | 是 | 稳定、语义检索价值高 |
| Issue/PR 讨论结论 | 是（沉淀后） | 仅沉淀结论性内容，过滤噪声 |
| 实时状态（CI 结果/开关） | 否 | 走 API/DB，避免过期 |
| 当前代码实现 | 否 | 走 Workspace 实时检索 |
| 周报 | 是 | 回写知识库，可检索 |

***

## 7. 上下文与长期记忆设计

### 7.1 记忆分层

回答「存什么、怎么存、何时取」三个问题，将记忆分为四层：

| 层级 | 内容 | 生命周期 | 存储 |
| --- | --- | --- | --- |
| 感知记忆 | 当前用户输入 | 单轮 | 内存 |
| 短期记忆 | 最近对话、工具结果 | 会话内 | Redis/PG |
| 长期记忆 | 历史摘要、关键结论 | 跨会话 | PG + 向量 |
| 实体记忆 | 仓库/人员/模块等实体关系 | 持久 | PG 关系表 |

### 7.2 上下文预算与渐进压缩

上下文由四类内容分别组织，按 Token 压力**逐级压缩**，而非简单截断：

```
flowchart LR
    M0[原始上下文] --> M1{Token 是否超预算}
    M1 -->|否| OK[直接装配]
    M1 -->|是| M2[1. 工具结果截断/摘要]
    M2 --> M3{仍超?}
    M3 -->|是| M4[2. 历史对话滚动摘要]
    M4 --> M5{仍超?}
    M5 -->|是| M6[3. 检索证据按相关度裁剪]
    M6 --> OK
```

- 最近对话保留原文，较早对话生成滚动摘要；
- 大段工具结果（如完整日志）先提取关键块，再按需回填；
- 始终保留系统 Prompt、当前问题与高相关证据不被压缩。

### 7.3 长期记忆的候选—批准机制

为避免错误结论被长期沿用，跨会话经验不直接生效：

1. 会话结束后，可复用经验进入 **Memory 候选区（pending）**；
2. 经**人工批准**后状态变为 confirmed，建立向量索引参与召回；
3. 记忆带置信度、来源与时间，支持过期与撤销；
4. 召回时标注「来自历史经验」，与实时证据区分。

***

## 8. 工具、MCP 与 Skill 设计

### 8.1 内置工具清单

| 工具 | 能力 | 读/写 |
| --- | --- | --- |
| `repo_health` | 仓库 Issues/PRs/CI 健康摘要 | 读 |
| `issue_analyze` | Issue 分诊分析 | 读 |
| `pr_review` | PR Diff 风险审查 | 读 |
| `ci_debug` | CI 失败日志分析 | 读 |
| `code_search` / `code_read` | Workspace 代码搜索/读取 | 读 |
| `knowledge_search` | RAG 历史资料检索 | 读 |
| `github_write_*` | 评论/标签/关闭 Issue 等 | **写（草稿）** |

<!--editor-kit-table-meta=%7B%22version%22%3A1%2C%22cells%22%3A%5B%7B%22row%22%3A5%2C%22col%22%3A0%2C%22ops%22%3A%5B%7B%22insert%22%3A%22*%22%2C%22attributes%22%3A%7B%22lmkr%22%3A%221%22%7D%7D%2C%7B%22insert%22%3A%22code_search%22%2C%22attributes%22%3A%7B%22inlineCode%22%3A%22true%22%7D%7D%2C%7B%22insert%22%3A%22%20%2F%20%22%7D%2C%7B%22insert%22%3A%22code_read%22%2C%22attributes%22%3A%7B%22inlineCode%22%3A%22true%22%7D%7D%2C%7B%22insert%22%3A%22%5Cn%22%7D%5D%7D%5D%7D-->

### 8.2 工具标准接口

所有工具实现统一契约，保证可被 ChatAgent 与 MCP 一致调用：

```python
class ToolResult(BaseModel):
    ok: bool
    data: dict | None = None
    error: dict | None = None
    evidences: list[Evidence] = []
```

工具注册时声明：名称、JSON Schema 入参、读写级别、所需权限、超时与重试策略。LLM 通过 Tool Calling 拿到的是经过校验的 Schema，而非自由文本。

### 8.3 MCP 外部能力接入

MCP（Model Context Protocol）用于把外部工具以标准协议接入：

- MCP Server 暴露 tools/resources，平台侧作为 MCP Client 发现并注册；
- 调用链：ChatAgent 选择 MCP 工具 → **输入校验** → MCP 调用 → 结果标准化回灌 → 进入后续分析；
- 新增外部工具无需修改核心编排，仅需配置与权限登记。

### 8.4 Skill Runtime（流程复用）

Skill 把稳定、多步的操作流程封装为可复用能力（如「发布前检查清单」「CI 排障 SOP」）：

- Skill = 编排好的步骤 + 所需工具 + 校验规则；
- 由 Runtime 执行，支持版本管理与单测；
- 与 MCP 的区别：MCP 接入「单个外部能力」，Skill 组织「可复用的多步流程」。

***

## 9. 数据模型设计

### 9.1 ER 关系总览

```
erDiagram
    REPO ||--o{ ISSUE : has
    REPO ||--o{ PULL_REQUEST : has
    REPO ||--o{ CI_RUN : has
    ISSUE ||--o{ ISSUE_COMMENT : has
    PULL_REQUEST ||--o{ PR_COMMENT : has
    CHAT_SESSION ||--o{ CHAT_MESSAGE : has
    CHAT_SESSION ||--o{ AGENT_RUN : has
    AGENT_RUN ||--o{ TOOL_CALL : has
    WORKFLOW_RUN ||--o{ TASK_RUN : contains
    ACTION_DRAFT ||--o{ AUDIT_LOG : produces
    REPO ||--o{ KNOWLEDGE_CHUNK : indexes
    REPO ||--o{ MEMORY : owns

    REPO {
        bigint id PK
        string full_name
        string provider
        string default_branch
        timestamptz synced_at
    }
    ISSUE {
        bigint id PK
        bigint repo_id FK
        int issue_number
        string title
        string state
        string priority
        string assignee
        jsonb triage
        timestamptz updated_at
    }
    PULL_REQUEST {
        bigint id PK
        bigint repo_id FK
        int pr_number
        string title
        string state
        jsonb review_result
        timestamptz updated_at
    }
    CI_RUN {
        bigint id PK
        bigint repo_id FK
        bigint run_number
        string conclusion
        text log_excerpt
        jsonb debug_result
    }
    CHAT_SESSION {
        uuid id PK
        bigint repo_id FK
        string title
        jsonb context
    }
    AGENT_RUN {
        uuid id PK
        uuid session_id FK
        string agent_type
        string status
        jsonb io
    }
    ACTION_DRAFT {
        uuid id PK
        bigint repo_id FK
        string action_type
        jsonb payload
        string status
        uuid requested_by
    }
    AUDIT_LOG {
        uuid id PK
        uuid draft_id FK
        string result
        jsonb detail
    }
    KNOWLEDGE_CHUNK {
        uuid id PK
        bigint repo_id FK
        string doc_id
        text content
        string vector_id
    }
    MEMORY {
        uuid id PK
        bigint repo_id FK
        string status
        float confidence
    }
```

### 9.2 核心表 DDL（PostgreSQL）

```sql
-- 仓库表
CREATE TABLE repo (
    id            BIGSERIAL PRIMARY KEY,
    provider      VARCHAR(32)  NOT NULL DEFAULT 'github',
    full_name     VARCHAR(255) NOT NULL,           -- owner/repo
    repo_url      TEXT NOT NULL,
    default_branch VARCHAR(128) NOT NULL DEFAULT 'main',
    credentials_ref TEXT,                          -- 凭据加密存储引用
    synced_at     TIMESTAMPTZ,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (provider, full_name)
);

-- Issue 表
CREATE TABLE issue (
    id           BIGSERIAL PRIMARY KEY,
    repo_id      BIGINT NOT NULL REFERENCES repo(id),
    issue_number INT NOT NULL,
    title        TEXT,
    state        VARCHAR(32) NOT NULL,             -- open/closed/...
    priority     VARCHAR(16),                     -- 分诊结果
    complexity   VARCHAR(16),
    assignee     VARCHAR(128),
    labels       JSONB NOT NULL DEFAULT '[]',
    triage       JSONB,                           -- 完整结构化分诊
    issue_url    TEXT,
    updated_at   TIMESTAMPTZ,
    UNIQUE (repo_id, issue_number)
);

-- Pull Request 表
CREATE TABLE pull_request (
    id            BIGSERIAL PRIMARY KEY,
    repo_id       BIGINT NOT NULL REFERENCES repo(id),
    pr_number     INT NOT NULL,
    title         TEXT,
    state         VARCHAR(32),
    review_result JSONB,                          -- PRReviewResult
    pr_url        TEXT,
    updated_at    TIMESTAMPTZ,
    UNIQUE (repo_id, pr_number)
);

-- CI 运行表
CREATE TABLE ci_run (
    id           BIGSERIAL PRIMARY KEY,
    repo_id      BIGINT NOT NULL REFERENCES repo(id),
    run_number   BIGINT NOT NULL,
    conclusion   VARCHAR(32),                     -- success/failure/...
    branch       VARCHAR(128),
    log_excerpt  TEXT,
    debug_result JSONB,
    html_url     TEXT,
    run_at       TIMESTAMPTZ,
    UNIQUE (repo_id, run_number)
);

-- 会话与消息
CREATE TABLE chat_session (
    id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repo_id  BIGINT NOT NULL REFERENCES repo(id),
    title    VARCHAR(255),
    context  JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE chat_message (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES chat_session(id),
    role       VARCHAR(16) NOT NULL,              -- user/assistant/tool
    content    TEXT,
    meta       JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 运行轨迹（三级）
CREATE TABLE agent_run (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES chat_session(id),
    parent_id  UUID REFERENCES agent_run(id),
    agent_type VARCHAR(64) NOT NULL,
    status     VARCHAR(32) NOT NULL,
    input      JSONB,
    output     JSONB,
    token_usage JSONB,
    started_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    finished_at TIMESTAMPTZ
);

CREATE TABLE workflow_run (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id  UUID NOT NULL REFERENCES chat_session(id),
    status      VARCHAR(32) NOT NULL,
    plan        JSONB,
    observation JSONB,
    started_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    finished_at TIMESTAMPTZ
);

CREATE TABLE task_run (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID NOT NULL REFERENCES workflow_run(id),
    task_key    VARCHAR(64) NOT NULL,
    status      VARCHAR(32) NOT NULL,
    depends_on  JSONB NOT NULL DEFAULT '[]',
    output      JSONB,
    error       JSONB,
    started_at  TIMESTAMPTZ,
    finished_at TIMESTAMPTZ
);

CREATE TABLE tool_call (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_run_id UUID NOT NULL REFERENCES agent_run(id),
    tool_name   VARCHAR(64) NOT NULL,
    arguments   JSONB,
    status      VARCHAR(32),
    result      JSONB,
    called_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 安全草稿与审计
CREATE TABLE action_draft (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repo_id     BIGINT NOT NULL REFERENCES repo(id),
    session_id  UUID REFERENCES chat_session(id),
    action_type VARCHAR(64) NOT NULL,             -- comment/label/close_issue/...
    payload     JSONB NOT NULL,
    status      VARCHAR(32) NOT NULL DEFAULT 'pending', -- pending/approved/rejected/executed/failed
    requested_by UUID,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    reviewed_at TIMESTAMPTZ
);

CREATE TABLE audit_log (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    draft_id   UUID NOT NULL REFERENCES action_draft(id),
    actor      VARCHAR(128),
    action     VARCHAR(64),
    result     VARCHAR(32),
    detail     JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 知识块与记忆
CREATE TABLE knowledge_chunk (
    id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repo_id   BIGINT NOT NULL REFERENCES repo(id),
    doc_id    VARCHAR(255) NOT NULL,
    chunk_idx INT NOT NULL,
    content   TEXT NOT NULL,
    meta      JSONB,
    vector_id VARCHAR(128),                       -- Milvus 主键
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE memory (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repo_id     BIGINT NOT NULL REFERENCES repo(id),
    kind        VARCHAR(32),
    content     TEXT NOT NULL,
    status      VARCHAR(16) NOT NULL DEFAULT 'pending', -- pending/confirmed/revoked
    confidence  REAL,
    source_run  UUID,
    vector_id   VARCHAR(128),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    approved_at TIMESTAMPTZ
);

-- 常用索引
CREATE INDEX idx_issue_repo_state ON issue(repo_id, state);
CREATE INDEX idx_pr_repo_state ON pull_request(repo_id, state);
CREATE INDEX idx_agent_run_session ON agent_run(session_id);
CREATE INDEX idx_draft_status ON action_draft(status);
CREATE INDEX idx_chunk_repo ON knowledge_chunk(repo_id);
```

### 9.3 Milvus 集合设计

- 集合 `knowledge_vectors`：字段 `id (varchar PK)`、`repo_id (int64)`、`embedding (FLOAT_VECTOR, dim 由模型决定)`、`chunk_id`、`doc_id`、`updated_at`；
- 集合 `memory_vectors`：仅写入 `status=confirmed` 的记忆；
- 检索必带 `expr = repo_id == {id}` 过滤表达式，保证物理隔离；
- 索引：HNSW（M=16, efConstruction=200），度量 COSINE。

***

## 10. API 接口设计

### 10.1 接口总览（REST + SSE）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/repos` | 接入/注册仓库 |
| POST | `/api/repos/{id}/sync` | 触发数据同步 |
| GET | `/api/repos/{id}/health` | 仓库健康全景 |
| POST | `/api/chat/stream` | 对话主入口（SSE 流式） |
| GET | `/api/sessions` | 会话列表 |
| GET | `/api/sessions/{id}/messages` | 会话消息 |
| GET | `/api/runs/workflow/{id}` | 工作流运行详情 |
| POST | `/api/drafts` | 创建写操作草稿 |
| GET | `/api/drafts?status=pending` | 待确认草稿 |
| POST | `/api/drafts/{id}/confirm` | 确认执行草稿 |
| POST | `/api/drafts/{id}/reject` | 驳回草稿 |
| POST | `/api/evals/run` | 触发评测 |
| GET | `/api/knowledge/search` | 知识检索（调试） |

### 10.2 对话主接口

请求：

```json
POST /api/chat/stream
{
  "repo_id": 12,
  "session_id": "uuid-or-null",
  "question": "检查当前 Issue、PR 和失败 CI，判断版本是否可以发布",
  "options": { "auto_execute": false, "max_steps": 10 }
}
```

响应：`Content-Type: text/event-stream`，事件类型如下：

| event | data 内容 | 含义 |
| --- | --- | --- |
| `session` | `{session_id}` | 会话建立 |
| `plan` | `{tasks:[...]}` | 执行计划（等待确认） |
| `tool_start` | `{tool, arguments}` | 工具开始 |
| `tool_end` | `{tool, status, evidences}` | 工具结束 |
| `task` | `{task_key, status, output}` | 子任务进度 |
| `observation` | `{warnings, gaps, conflicts}` | Observer 提醒 |
| `token` | `{delta}` | 回答文本增量 |
| `draft` | `{draft_id, action_type}` | 请求草稿确认 |
| `done` | `{answer, evidences, next_actions}` | 完成 |
| `error` | `{code, message}` | 错误 |

### 10.3 错误码规范

| HTTP | code | 含义 |
| --- | --- | --- |
| 400 | VALIDATION_ERROR | 入参/Pydantic 校验失败 |
| 401 | UNAUTHORIZED | 未认证 |
| 403 | FORBIDDEN | 无仓库/写操作权限 |
| 404 | REPO_NOT_FOUND | 仓库不存在 |
| 409 | DRAFT_CONFLICT | 草稿状态冲突 |
| 422 | CONTEXT_BUDGET_EXCEEDED | 上下文预算超限且无法压缩 |
| 429 | RATE_LIMITED | 限流 |
| 502 | UPSTREAM_TOOL_ERROR | GitHub/MCP 上游错误 |
| 504 | WORKFLOW_TIMEOUT | 工作流超时 |

***

## 11. 安全与人工确认设计

### 11.1 写操作门禁

模型不直接调用任何写 API。所有写操作走 **ActionDraft 流程**：

```
sequenceDiagram
    participant LLM as Agent
    participant SVC as 草稿服务
    participant CHK as 权限/规则校验
    participant H as 人工
    participant GH as GitHub API
    participant AUD as AuditLog

    LLM->>SVC: 提出写操作意图
    SVC->>CHK: 角色权限 + 规则校验
    CHK -->|不通过| SVC: 拒绝并说明
    CHK -->|通过| SVC: 生成 ActionDraft(pending)
    SVC-->>H: 推送待确认草稿
    H->>SVC: confirm / reject
    alt confirm
        SVC->>GH: 执行写操作
        GH-->>SVC: 执行结果
        SVC->>AUD: 记录执行结果
    else reject
        SVC->>AUD: 记录驳回
    end
```

### 11.2 安全控制矩阵

| 机制 | 设计 |
| --- | --- |
| ActionDraft | 评论/标签/关闭 Issue 等先生成草稿，不直接执行 |
| RBAC | 角色（viewer/editor/maintainer/admin），写操作按角色授权 |
| 规则校验 | 校验目标仓库、动作合法性、参数白名单 |
| 人工确认 | 高风险动作必须二次确认；可配置只读流程自动执行 |
| AuditLog | 每次执行/驳回留痕，含操作人、时间、入参、结果，不可篡改 |
| 凭据管理 | GitHub Token 等加密存储（KMS/密文），日志脱敏 |
| 注入防护 | 外部内容作为「数据」而非指令，Prompt 与工具输入隔离 |
| 限流配额 | 按用户/仓库限流，防止工具滥用与成本失控 |

**核心分界：模型提出操作，系统检查执行条件，人做最终决定。**

***

## 12. 可观测性设计

### 12.1 三级运行轨迹

| 级别 | 记录 | 用途 |
| --- | --- | --- |
| AgentRun | 单个 Agent 的输入/输出/Token | 定位单次决策问题 |
| WorkflowRun | 计划、观察、状态流转 | 还原多 Agent 协作 |
| TaskRun | 子任务状态、依赖、错误 | 定位失败任务 |
| ToolCall | 工具名、参数、状态、结果 | 定位参数/上游错误 |

### 12.2 可观测能力

- **SSE 实时进度**：规划、工具调用、任务状态实时推送前端；
- **结构化日志**：统一 TraceID 贯穿 API → Agent → 工具 → 数据层；
- **指标 Metrics**：首 token 延迟、工作流耗时、工具成功率、Token 成本、各 Agent 置信度分布；
- **排障路径**：回答出错时，沿运行记录判断是「工具参数错误 / 证据不足 / 任务结论冲突」中的哪一类；
- **成本追踪**：按会话/仓库/Agent 汇总 Token 与调用次数，支撑预算治理。

***

## 13. 评测体系（Agent Eval）

### 13.1 评测分层

```
flowchart LR
    E1[固定评测集<br/>黄金问答] --> E2[RAGAS<br/>检索/生成质量]
    E1 --> E3[逐题证据检查<br/>引用正确性]
    E1 --> E4[硬规则<br/>安全/格式/轨迹]
    E2 --> R[评测报告]
    E3 --> R
    E4 --> R
    R --> G[回归门禁: 通过/退步/失败原因]
```

### 13.2 评测维度

| 维度 | 指标/方法 |
| --- | --- |
| 检索质量 | RAGAS：Context Precision/Recall、Answer Relevancy、Faithfulness |
| 证据正确性 | 引用是否真实存在、是否支撑结论（逐题核对） |
| 执行过程 | 工具选择是否正确、参数是否合法、是否有越权写操作 |
| 硬规则 | 输出结构合规、安全草稿 100% 触发、停止条件生效 |
| 任务效果 | 分类准确率、根因命中率、合入建议与专家标注一致性 |
| 回归 | 同一组问题在每次改动后复测，记录改善/退步 |

### 13.3 回归机制

- 维护版本化的固定评测集（含 Issue/PR/CI 各场景与边界用例）；
- 任何 Prompt、检索配置、工具逻辑变更，CI 中自动跑同一评测集；
- 关键指标低于基线则阻断合并；报告留存每次结果与失败原因，形成可追溯的质量曲线。

***

## 14. 前端设计

### 14.1 技术栈

Next.js（App Router）+ React + TypeScript + Tailwind CSS + React Query（SSE 使用 EventSource）。

### 14.2 页面布局（三栏）

```
flowchart LR
    subgraph 左栏
        P1[项目/仓库列表]
        P2[会话列表]
        P3[添加项目]
    end
    subgraph 中栏
        M1[总览统计卡片]
        M2[工作流/计划过程]
        M3[对话区 + SSE 进度]
        M4[输入框/快捷指令]
    end
    subgraph 右栏
        W1[Workspace 切换 Issue/PR/CI/知识库]
        W2[筛选: 状态/负责人/时间]
        W3[实体详情列表]
    end
```

- **左栏**：项目与会话管理；
- **中栏**：仓库统计、工作流计划与执行过程、对话流（含工具调用与引用气泡）；
- **右栏 Workspace**：Issue/PR/CI/知识库切换与详情；
- **交互要点**：计划确认、草稿确认弹窗、证据引用可点击跳转、流式打字机效果、运行状态实时高亮。

### 14.3 关键前端状态

会话状态、SSE 事件流缓冲、草稿确认队列、工作流 DAG 可视化、仓库与筛选条件，均通过 React Query + 局部状态管理，SSE 事件归一化后驱动 UI。

***

## 15. 技术选型

| 模块 | 技术 | 选型理由 |
| --- | --- | --- |
| 前端 | Next.js、React、TypeScript、Tailwind、React Query | SSR/路由成熟、类型安全、SSE 集成简单 |
| 后端 | Python、FastAPI、Pydantic | 异步高性能、原生数据校验、生态贴合 AI |
| ORM/迁移 | SQLAlchemy、Alembic | 成熟稳定、迁移可版本化 |
| Agent 编排 | LangChain、LangGraph、原生 Tool Calling | 状态图/循环/人机节点原生支持，工具生态丰富 |
| 关系存储 | PostgreSQL | JSONB、事务、全文检索，结构化 + 运行记录 |
| 向量存储 | Milvus | 大规模向量、HNSW、元数据过滤 |
| 检索 | Embedding、混合检索、RRF、Rerank | 兼顾语义与关键词，证据质量高 |
| 实时通信 | SSE | 单向流式进度，实现轻、兼容好 |
| 扩展协议 | MCP、Skill Runtime | 外部工具标准化接入、流程复用 |
| 评测 | Ragas、pytest、pytest-asyncio | 检索质量量化 + 链路单测 |
| 部署 | Docker、Docker Compose | 本地/测试环境一键编排 |
| 模型接入 | OpenAI 兼容接口 | 模型可替换，避免厂商锁定 |

***

## 16. 部署架构

### 16.1 容器拓扑（Docker Compose）

```
flowchart TB
    subgraph Browser
        B[浏览器]
    end
    subgraph Compose["Docker Compose"]
        FE[nextjs 前端]
        API[fastapi 应用/Agent 可多副本]
        W[worker 工作流执行]
        PG[(postgres)]
        MV[(milvus standalone)]
        RD[(redis 缓存/队列)]
    end
    EXT[GitHub API / MCP Servers / LLM OpenAI兼容接口]
    B --> FE --> API
    API --> RD
    RD --> W
    API --> PG
    W --> PG
    API --> MV
    W --> MV
    API --> EXT
    W --> EXT
    VOL[Git 工作区卷 / 数据卷] --> W
```

### 16.2 服务说明与资源建议

| 服务 | 职责 | 建议资源（测试环境） |
| --- | --- | --- |
| nextjs | 前端 | 0.5C / 512M |
| fastapi | API + 同步 Agent | 1C / 1G，可水平扩副本 |
| worker | 长工作流/同步任务 | 1C / 1G，按队列扩 |
| postgres | 结构化数据 | 1C / 2G + 持久卷 |
| milvus | 向量检索 | 2C / 4G + 持久卷 |
| redis | 缓存/任务队列 | 0.5C / 512M |

- 应用与 worker 无状态，通过 Redis 队列分发工作流任务；
- Git 工作区、PG、Milvus 数据均挂载持久化卷；
- 密钥通过环境变量/`.env`（生产用密钥管理服务）注入，不入库不入镜像；
- 生产演进：容器编排可迁移至 K8s，Milvus 改集群版，前置网关做限流与鉴权。

***

## 17. 工程目录结构

```
devflow-ai/
├── frontend/                     # Next.js 前端
│   ├── app/
│   ├── components/
│   ├── lib/                      # SSE client, api
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── main.py               # FastAPI 入口
│   │   ├── api/                  # 路由: chat/repos/drafts/evals
│   │   ├── core/                 # 配置/安全/日志/异常
│   │   ├── agents/               # 各 Agent 定义与 prompt
│   │   │   ├── chat_agent.py
│   │   │   ├── issue_agent.py
│   │   │   ├── pr_agent.py
│   │   │   ├── ci_agent.py
│   │   │   └── workflow/         # planner/orchestrator/observer/synthesis
│   │   ├── tools/                # 内置工具
│   │   ├── mcp/                  # MCP client 适配
│   │   ├── skills/               # Skill Runtime
│   │   ├── rag/                  # 切分/embedding/混合检索/rerank
│   │   ├── memory/               # 上下文预算/长期记忆
│   │   ├── models/               # Pydantic schemas
│   │   ├── db/                   # SQLAlchemy models / repositories
│   │   ├── services/             # 草稿/审计/同步/周报
│   │   └── evals/                # 评测集与 ragas 任务
│   ├── alembic/                  # 数据库迁移
│   ├── tests/
│   ├── pyproject.toml
│   └── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

***

## 18. 开发里程碑与排期

按 **5 个阶段、约 12 周（3 个月）** 组织，每阶段都有可演示产出与验收标准。

| 阶段 | 周期 | 主要内容 | 交付物 / 验收标准 |
| --- | --- | --- | --- |
| M0 基础与准备 | 第 1–2 周 | 需求细化、环境搭建、模型接入、结构化输出、Tool Calling 原型、手写 Agent Loop | 跑通单工具调用闭环；框架骨架入库 |
| M1 数据底座 | 第 3–5 周 | 仓库接入、GitHub 同步（Issue/PR/CI）、Git 工作区、PG 表与迁移、数据分流 | 一键同步并生成仓库健康全景；数据按通道隔离 |
| M2 RAG 与记忆 | 第 6–7 周 | 文档解析切分、Milvus、混合检索+RRF+Rerank、引用、上下文预算、记忆候选/批准 | 知识问答带引用；空召回可诊断；长对话不健忘 |
| M3 专用 Agent 与多 Agent | 第 8–10 周 | Issue/PR/CI 专用 Agent、LangGraph 工作流、并行调度、Observer、Synthesis、SSE | 完成发布检查工作流；冲突/缺口可标注；进度实时推送 |
| M4 安全、评测与上线 | 第 11–12 周 | ActionDraft/RBAC/AuditLog、可观测、Ragas+pytest 评测集、Docker Compose、压测与文档 | 写操作 100% 人工确认；评测回归通过；一键部署 |

**关键路径：** 数据底座（M1）→ RAG/记忆（M2）→ 多 Agent 工作流（M3），安全与评测在 M4 收口并贯穿各阶段。

### 18.1 团队分工建议

- 后端/Agent 组：Agent、工作流、工具、RAG、记忆；
- 数据组：同步、PG/Milvus、迁移；
- 前端组：三栏界面、SSE、草稿确认；
- 测试/平台组：评测集、pytest、可观测、Docker 部署。

***

## 19. 关键设计取舍与风险

### 19.1 设计取舍

| 决策点 | 取舍 | 理由 |
| --- | --- | --- |
| 当前代码不进 RAG | 实时 Workspace 检索，牺牲部分速度换真实性 | 避免过期文档误导当前实现判断 |
| 写操作默认人工确认 | 牺牲自动化程度换安全可控 | 助手定位，外部系统不可被模型擅自修改 |
| 混合检索 + Rerank | 增加链路复杂度与延迟 | 显著提升证据质量，可通过缓存/Top-N 平衡 |
| 记忆候选—批准 | 增加人工环节 | 防止错误结论被长期沿用 |
| 有限重规划（≤2） | 极端缺口可能无法完全补齐 | 避免工作流无限空转，缺口显式标注 |
| SSE 而非 WebSocket | 仅支持单向流 | 场景为服务端单向推送，SSE 更简单可靠 |

### 19.2 风险与应对

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| 上下文超限 | 长任务无法完成 | 渐进压缩 + 摘要 + 证据裁剪，设硬预算 |
| 工具/上游不稳定 | 工作流中断 | 错误隔离、重试、降级、失败跳过下游 |
| 幻觉/无证据结论 | 误导决策 | 证据强制引用、无证据显式标注、Eval 拦截 |
| 多 Agent 结论冲突 | 结论不可用 | Observer 检测并保留双方证据，人工裁决 |
| 成本失控 | Token 费用高 | 限流、预算、缓存、按仓库成本监控 |
| 多租户数据泄露 | 安全事故 | repo_id 物理过滤、权限校验、审计 |
| 模型能力/厂商变化 | 链路受影响 | OpenAI 兼容接口抽象，模型可替换 + 回归评测 |

***


> （注：部分内容由豆包 AI 生成）