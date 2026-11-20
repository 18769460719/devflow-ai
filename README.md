# DevFlow AI

> 面向 GitHub 研发协作全链路的多智能体研发助手：先定位、再取证、做判断、留痕迹。

DevFlow AI 将 Issue、Pull Request、CI、代码仓库与团队知识库连接到统一的协作工作流中。系统通过 RAG 检索真实证据，由多个专用 Agent 分工分析，再把可追溯的建议交给工程师做最终决策。

项目坚持一个边界：**助手，而非替代者**。所有外部写操作默认只生成草稿，只有经过人工确认后才会执行。

## 项目状态

> 当前处于设计与原型阶段，仓库将按下方路线图逐步实现。README 中的架构和接口代表 v1.0 目标设计，不表示所有能力均已可用。

完整的背景、数据模型、接口、安全与部署方案见 [项目设计文档](docs/DevFlow-AI-项目设计文档.md)。

## 为什么需要 DevFlow AI

一次“这个 PR 能不能合”的判断，通常需要同时检查需求背景、代码改动、Review 意见、CI 结果和团队规范。信息散落在多个系统中，不仅准备成本高，也容易遗漏关键证据。

DevFlow AI 希望把这套过程变成可复用、可观察、可评测的工程工作流：

- 自动收集与问题相关的研发上下文；
- 让专用 Agent 分别处理 Issue、PR 和 CI；
- 强制结论绑定真实证据与可定位引用；
- 对证据缺口和 Agent 冲突进行显式检查；
- 把高风险动作留给人类确认。

## 核心能力

| 能力 | 说明 |
| --- | --- |
| 仓库健康全景 | 汇总 Issues、PRs 与 CI 状态，快速识别阻塞项 |
| Issue 智能分诊 | 分类、优先级、复杂度、推荐负责人和行动项提取 |
| PR 风险审查 | 结合 Diff、关联 Issue、CI 与 Review 给出风险和合入建议 |
| CI 智能排障 | 从失败日志中定位根因、提取关键错误并生成修复步骤 |
| 多 Agent 协作 | Planner、专用 Agent、Observer 与 Synthesis 分工协作 |
| 研发知识问答 | 通过混合检索、Rerank 与引用生成可追溯回答 |
| 长对话与记忆 | 采用上下文预算、渐进压缩和人工批准的长期记忆 |
| 安全草稿机制 | 评论、标签、关闭 Issue 等写操作先生成 ActionDraft |
| Agent Eval | 使用固定评测集、RAGAS、证据检查和硬规则持续回归 |

## 典型工作流

```mermaid
flowchart LR
    U[用户提问] --> C[组装仓库与会话上下文]
    C --> P[Planner 拆解任务]
    P --> I[Issue Agent]
    P --> R[PR Review Agent]
    P --> D[CI Debug Agent]
    I --> O[Observer 检查证据与冲突]
    R --> O
    D --> O
    O -->|证据不足| P
    O -->|证据充分| S[Synthesis 汇总结论]
    S --> A{是否包含写操作}
    A -->|否| E[返回结论、证据与下一步]
    A -->|是| H[生成草稿并等待人工确认]
```

## 总体架构

```mermaid
flowchart TB
    UI[Next.js Web UI] --> API[FastAPI / SSE]
    API --> AGENT[Agent 协作层]
    AGENT --> TOOLS[GitHub / Workspace / MCP Tools]
    AGENT --> RAG[RAG 与 Memory]
    TOOLS --> PG[(PostgreSQL)]
    RAG --> PG
    RAG --> MV[(Milvus)]
    AGENT --> RD[(Redis / Worker Queue)]
    TOOLS --> GH[GitHub API]
    TOOLS --> WS[Git Workspace]
```

系统按五层组织：用户层、应用服务层、智能协作层、知识与工具层、数据基础层。应用与工作流节点保持无状态，运行状态、证据与审计记录持久化到外部存储，以便水平扩展和问题追踪。

## Agent 角色

| Agent | 职责 |
| --- | --- |
| ConversationAgent | 理解意图、选择工具并驱动 Agent Loop |
| IssueAgent | Issue 分类、优先级、复杂度与行动项分析 |
| PRReviewAgent | 代码变更风险分析与合入建议 |
| CIDebugAgent | CI 失败根因定位与修复建议 |
| PlannerAgent | 将复杂目标拆解为带依赖关系的任务 DAG |
| ObserverAgent | 检查证据缺口、结论冲突和安全门禁 |
| SynthesisAgent | 汇总子结论，输出统一建议与待确认项 |

## 证据与数据分流

DevFlow AI 不把所有信息都塞进向量库，而是根据时效性选择权威来源：

| 数据 | 获取方式 |
| --- | --- |
| 当前代码 | Git Workspace 实时检索 |
| Issue / PR / CI 状态 | GitHub API 或 PostgreSQL 近实时同步数据 |
| 历史文档、规范与沉淀讨论 | Milvus + 关键词索引的混合 RAG |
| 跨会话经验 | 经人工批准后进入长期记忆 |

RAG 链路采用结构感知切分、向量召回与 BM25 双路检索、RRF 融合、Cross-Encoder 重排，并在检索时强制按 `repo_id` 隔离。

## 安全原则

- **证据优先**：结论必须附带可定位引用；证据不足时明确说明。
- **人工确认**：模型不直接调用外部写 API，所有写操作先进入 `ActionDraft`。
- **最小权限**：使用 RBAC、参数白名单、仓库范围校验和限流配额。
- **完整审计**：保留 AgentRun、WorkflowRun、TaskRun、ToolCall 与 AuditLog。
- **注入隔离**：外部内容视为数据，而不是系统指令。
- **有限循环**：限制 Agent 步数、重试次数、重规划次数、Token 预算与总超时。

## 技术栈

| 层级 | 技术选型 |
| --- | --- |
| 前端 | Next.js、React、TypeScript、Tailwind CSS、React Query |
| 后端 | Python、FastAPI、Pydantic、SQLAlchemy、Alembic |
| Agent | LangChain、LangGraph、原生 Tool Calling |
| 数据 | PostgreSQL、Milvus、Redis、Git Workspace |
| 检索 | Embedding、BM25、RRF、Rerank |
| 扩展 | MCP、Skill Runtime |
| 评测 | RAGAS、pytest、pytest-asyncio |
| 部署 | Docker、Docker Compose |
| 模型 | OpenAI 兼容接口，可替换模型提供方 |

## 规划中的目录结构

```text
devflow-ai/
├── frontend/                  # Next.js 前端
│   ├── app/
│   ├── components/
│   └── lib/
├── backend/
│   ├── app/
│   │   ├── api/              # chat / repos / drafts / evals
│   │   ├── agents/           # Chat、Issue、PR、CI 与工作流 Agent
│   │   ├── tools/            # 内置工具
│   │   ├── rag/              # 切分、检索、融合与重排
│   │   ├── memory/           # 上下文与长期记忆
│   │   ├── mcp/              # MCP 适配
│   │   ├── services/         # 同步、草稿、审计与周报
│   │   └── evals/            # 评测集与回归任务
│   ├── alembic/
│   └── tests/
├── docs/
├── docker-compose.yml
└── README.md
```

## 目标 API

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/api/repos` | 接入仓库 |
| `POST` | `/api/repos/{id}/sync` | 触发数据同步 |
| `GET` | `/api/repos/{id}/health` | 获取仓库健康全景 |
| `POST` | `/api/chat/stream` | SSE 对话主入口 |
| `GET` | `/api/runs/workflow/{id}` | 查询工作流运行详情 |
| `POST` | `/api/drafts/{id}/confirm` | 人工确认并执行草稿 |
| `POST` | `/api/evals/run` | 运行评测 |

## 路线图

- [ ] **M0｜基础与准备**：工程骨架、模型接入、结构化输出、Tool Calling 原型
- [ ] **M1｜数据底座**：GitHub 同步、Git Workspace、PostgreSQL 模型与迁移
- [ ] **M2｜RAG 与记忆**：混合检索、引用、上下文预算与记忆审批
- [ ] **M3｜专用 Agent 与协作**：Issue / PR / CI Agent、LangGraph、SSE 进度
- [ ] **M4｜安全、评测与上线**：ActionDraft、RBAC、审计、回归评测与 Compose 部署

## 目标指标

- 单次 PR 审查的证据准备耗时下降至少 60%；
- 回答引用覆盖率不低于 95%；
- 无证据结论占比不高于 2%；
- 写操作 100% 经过草稿与人工确认；
- 多 Agent 工作流 P95 完成时间不高于 90 秒；
- 核心服务可用性达到 99.5%。

## 参与贡献

项目仍处于早期阶段。欢迎通过 Issue 讨论场景、架构、评测集和安全边界；正式开发流程与贡献规范将在 M0 阶段补充。

## License

许可证尚未确定。在正式选择开源许可证前，默认保留所有权利。
