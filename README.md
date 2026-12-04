# DevFlow AI

> 面向 GitHub 研发协作全链路的多智能体研发助手：先定位、再取证、做判断、留痕迹。

DevFlow AI 将 Issue、Pull Request、CI、代码仓库与团队知识库连接到统一的协作工作流中。系统通过 RAG 检索真实证据，由多个专用 Agent 分工分析，再把可追溯的建议交给工程师做最终决策。

项目坚持一个边界：**助手，而非替代者**。所有外部写操作默认只生成草稿，只有经过人工确认后才会执行。

## 项目状态

> 当前处于设计与原型阶段，仓库将按下方路线图逐步实现。README 中的架构和接口代表 v1.0 目标设计，不表示所有能力均已可用。

完整的背景、数据模型、接口、安全与部署方案见 [项目设计文档](docs/DevFlow-AI-项目设计文档.md)。

## 文档索引

| 文档 | 内容 | 状态 |
| --- | --- | --- |
| [软件需求规格说明书（SRS）](docs/DevFlow-AI-软件需求规格说明书SRS.md) | 89 条需求（45 FR / 22 NFR / 16 UI·SIR·CIR / 6 DR），带编号、优先级与验收标准 | v1.0 定稿 |
| [需求调研报告](docs/DevFlow-AI-需求调研报告.md) | 调研对象与方法、5 类干系人、现状痛点、E01～E07 公开证据、附录 A 用户故事清单 | v1.0 |
| [用例规格说明](docs/DevFlow-AI-用例规格说明.md) | 17 个用例（UC-01～UC-17）：参与者、主流程、备选/异常流程、关联需求 | v1.0 |
| [分析模型](docs/DevFlow-AI-分析模型.md) | 用例图、类图、2 张状态图、17 张顺序图的说明与核对表 | v1.0 |
| [需求追溯矩阵](docs/DevFlow-AI-需求追溯矩阵.md) | 需求 ID ↔ 用例编号 ↔ 模型元素 三层对照，含 26 条用户故事反查 | v1.0 |
| [项目设计文档](docs/DevFlow-AI-项目设计文档.md) | 架构、Agent、RAG、数据模型、接口与部署方案 | 设计中 |
| [变更记录](CHANGELOG.md) | 需求基线与交付物的变更历史 | 持续更新 |
| [贡献指南](CONTRIBUTING.md) | 变更通道：先开 Issue，再走 PR，并同步追溯矩阵 | 生效 |

模型源文件在 [`models/`](models/)，图是产物、源文件是真相：改完 `.puml` 重新生成 `docs/images/` 即可（见 [models/README.md](models/README.md)）。

### 当前检查点状态

第 3 课（SRS 定稿）与第 4 课（分析建模）的交付物：

- [x] 用户故事 Issue ≥ 20 条，含 ≥ 3 条非功能，每条带 Given/When/Then 与调研证据（现有 26 条）
- [x] SRS 三块结构：功能需求（用例编号 + 描述 + 验收标准）、非功能需求（性能/安全/可用性，带指标）、约束条件
- [x] 用例图 + 17 个用例的规格说明（主/次参与者齐全，动宾短语命名）
- [x] 分析模型：类图、状态图、顺序图，源文件入 `models/` 目录
- [x] 需求追溯矩阵（需求 ID ↔ 用例编号 ↔ 模型元素）
- [x] 变更通道：Issue 模板 + PR 模板 + 贡献指南
- [ ] 待指派：`US-21`～`US-26`（Issue #22～#27）的负责人

## v1.0 交付说明（本次补齐了什么）

> 本仓库此前只有 SRS 与设计文档；本次按第 3 课（SRS 定稿）与第 4 课（分析建模）的检查点，把"需求 → 用例 → 模型 → 追溯"这条链路补全，并建立变更通道。**既有需求编号零改动**，只做补齐与对齐。

### 一、按检查点看交付物

| 讲义检查点 | 本次产物 | 位置 |
| --- | --- | --- |
| 用户故事 ≥ 20 条、含非功能、带 Given/When/Then 与证据 | 沿用已有的 26 条（US-01～US-26），本次按用例归位；证据索引见调研报告 E01～E07 | Issue #1～#27、`docs/DevFlow-AI-需求调研报告.md` |
| SRS 三块结构（功能 / 非功能 / 约束），非功能带数字 | 保留原结构，补版本记录、用例级追溯、用例索引 | `docs/DevFlow-AI-软件需求规格说明书SRS.md` |
| 用例图：参与者=小人、用例=椭圆动宾短语、方框=系统边界 | 17 个用例 + 7 主参与者 + 4 次参与者（外部系统用虚线） | `models/use-case.puml` → `docs/images/用例图.png` |
| 用例规格：主流程 + 备选/异常流（不能只有成功路径） | 17 个用例逐个写明前置条件、主成功场景、异常流程、后置条件、关联需求 | `docs/DevFlow-AI-用例规格说明.md` |
| 类图：类=名词、属性=数据、关联标多重性 | 5 个包 23 个类，关联全部标 `1` / `0..*` / `1..*`；文档里逐条点名用例覆盖 | `models/class-diagram.puml` → `docs/images/类图.png` |
| 状态图：每状态有进有出、含异常路径 | 2 张：动作草稿（失败/驳回/超时过期）、工作流运行（重规划/超时降级） | `models/state-*.puml` |
| 顺序图：每张报出对应用例、数据库不主动发起 | 17 张，一用例一图，标题直接写 `UC-01`～`UC-17`；数据库只被调用 | `models/sequence-*.puml` |
| 模型源文件入库、可再生成 | 21 个 `.puml`（17 个用例各一张顺序图）+ 再生成命令说明 | `models/`、`models/README.md` |
| 追溯矩阵：需求 ID ↔ 用例编号 ↔ 模型元素 | 三列对照，覆盖 45 FR + 22 NFR + 22 条 UI/SIR/CIR/DR，附 26 条用户故事反查 | `docs/DevFlow-AI-需求追溯矩阵.md` |
| 变更通道：改需求一律 Issue + PR | 三类 Issue 模板 + PR 模板 + 贡献指南 + 变更记录 | `CONTRIBUTING.md`、`.github/`、`CHANGELOG.md` |

### 二、本次新增/修改的文件

**新增**

```text
docs/DevFlow-AI-用例规格说明.md      # 17 个用例：参与者、主/备选流程、关联需求
docs/DevFlow-AI-分析模型.md          # 三张图的分工、用例覆盖核对表、取舍说明
docs/DevFlow-AI-需求追溯矩阵.md      # 需求 ID ↔ 用例编号 ↔ 模型元素（三列）
docs/发布说明-v1.0.md                # v1.0 Release 描述（可直接粘贴到 GitHub Release）
models/                             # 21 个 PlantUML 源文件 + README（再生成方法）
models/README.md
docs/images/                        # 21 张渲染图（由 models/*.puml 生成）
CONTRIBUTING.md                     # 变更通道与评审检查清单
CHANGELOG.md                        # 变更记录（v1.0 基线）
.github/ISSUE_TEMPLATE/user_story.md      # 用户故事模板（四件套）
.github/ISSUE_TEMPLATE/change_request.md  # 需求变更模板（先 Issue 再改文件）
.github/ISSUE_TEMPLATE/bug_report.md      # 缺陷模板
.github/ISSUE_TEMPLATE/config.yml
.github/PULL_REQUEST_TEMPLATE.md    # PR 模板（含影响的需求编号与自查清单）
```

**修改**

| 文件 | 改动 |
| --- | --- |
| `docs/DevFlow-AI-软件需求规格说明书SRS.md` | ① 文档信息表加"配套文档"；② 新增「版本记录」；③ 7.3 追溯矩阵由"需求→设计模块"升级为"需求→用例编号→模型元素"；④ 新增「附录 B 用例编号索引」 |
| `README.md` | 新增「文档索引」「当前检查点状态」「v1.0 交付说明」；「参与贡献」改为指向变更通道 |

### 三、怎么验证这些产物

1. **用例与需求对得上**：打开 `docs/DevFlow-AI-需求追溯矩阵.md` 第 5 节，45/45 FR、22/22 NFR 都应有用例；
2. **图能重画**：任取一个 `models/*.puml`，按 `models/README.md` 的命令重新生成，应与 `docs/images/` 一致；
3. **异常路径没漏**：看 `docs/DevFlow-AI-分析模型.md` 第 2 节，状态图的失败/驳回/超时支路都在；
4. **变更通道能用**：新建 Issue 时能看到"用户故事 / 需求变更 / 缺陷"三类模板。

### 四、仍待人工完成

| 事项 | 原因 | 怎么做 |
| --- | --- | --- |
| 指派 `US-21`～`US-26`（#22～#27）负责人 | 需要仓库写权限 | Issue 右侧 Assignees 选择成员 |
| 打 tag / 发 Release `v1.0` | 需要仓库写权限 | Releases → Draft a new release → tag `v1.0`，描述粘贴 `docs/发布说明-v1.0.md` |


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

变更通道已生效，规则见 [贡献指南](CONTRIBUTING.md)：

- 需求新增/修改：先开「需求变更」Issue → 改文件 → 走 PR → 同步追溯矩阵与 `CHANGELOG.md`；
- 用户故事：用「用户故事」模板，必须带 Given/When/Then 验收标准与调研证据；
- 缺陷：用「缺陷」模板，附三级运行记录（会话 → 工作流 → 任务）；
- 直接往 `main` 推需求改动不被接受，`main` 只接受 PR 合并。

## License

许可证尚未确定。在正式选择开源许可证前，默认保留所有权利。
