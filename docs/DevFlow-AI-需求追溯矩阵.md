# DevFlow AI 需求追溯矩阵 v1.0

> 文档编号：DEVFLOW-TRACE-001　版本：v1.0　更新：2026-12-04
> 作用：把「需求 → 用例 → 模型元素」三层对上，**任意一条需求都能追到一个用例、再到一张图里的类/状态/生命线**。
> 维护规则：需求变更走 Issue + PR（见 `CONTRIBUTING.md`），合并后同步更新本文件，并在 `CHANGELOG.md` 记一行。

## 0. 编号规则

| 前缀 | 含义 | 归属文档 |
| --- | --- | --- |
| `FR-模块-nnn` | 功能需求（45 条） | SRS 第 3 章 |
| `NFR-类别-nnn` | 非功能需求（22 条） | SRS 第 5 章 |
| `UI-/SIR-/CIR-nnn` | 界面 / 系统接口 / 通信接口需求（16 条） | SRS 第 4 章 |
| `DR-nnn` | 数据需求（6 条） | SRS 第 6 章 |
| `UC-nn` | 用例编号（17 个） | `docs/DevFlow-AI-用例规格说明.md` |
| `US-nn` | 用户故事（26 条，对应仓库 Issue #1–#27） | GitHub Issue；调研证据见 `docs/DevFlow-AI-需求调研报告.md` 第 7 节 E01～E07 |

模型元素记法：`类:名字` / `状态图:名字.状态` / `顺序图:名字` / `包:名字`。

---

## 1. 功能需求 → 用例 → 模型元素（45 条）

| 需求 ID | 需求名称 | 用例编号 | 模型元素 | 用户故事 |
| --- | --- | --- | --- | --- |
| FR-SYNC-001 | 仓库注册接入 | UC-01 | 类:仓库Repo；顺序图:UC-10(写操作确认前置)；顺序图:UC-01 | US-04 |
| FR-SYNC-002 | 研发数据同步 | UC-02 | 类:仓库Repo、Issue、PullRequest、CIRun；顺序图:UC-02 | US-03 |
| FR-SYNC-003 | 代码工作区准备 | UC-02 | 类:仓库Repo（defaultBranch）、代码改动Diff；顺序图:UC-02 | US-03 |
| FR-SYNC-004 | 数据分流处理 | UC-02 | 类:知识块KnowledgeChunk；包:证据与知识；顺序图:UC-02 | US-03 |
| FR-REPO-001 | 健康摘要生成 | UC-03 | 类:仓库Repo／Issue／PullRequest／CIRun；顺序图:UC-03 | US-05 |
| FR-REPO-002 | 状态筛选与下钻 | UC-04 | 类:Issue、PullRequest、CIRun；顺序图:UC-04 | US-06 |
| FR-ISSUE-001 | Issue 自动分析 | UC-05 | 类:Issue、IssueAgent、智能体运行AgentRun；顺序图:UC-05 | US-07、US-08 |
| FR-ISSUE-002 | 分诊结果可追溯 | UC-05 | 类:证据引用Evidence、AgentRun；顺序图:UC-05 | US-07、US-08 |
| FR-ISSUE-003 | 行动项提取 | UC-05 | 类:Issue.triage、Issue；顺序图:UC-05 | US-07 |
| FR-PR-001 | 代码变更理解 | UC-06、UC-07 | 类:PullRequest、代码改动Diff（1..*）；顺序图:UC-06、UC-07 | US-02 |
| FR-PR-002 | 风险识别与合入决策 | UC-06 | 类:PRReviewAgent、PullRequest.reviewResult；顺序图:UC-06 | US-01 |
| FR-PR-003 | 关联证据汇总 | UC-06 | 类:证据引用Evidence、SynthesisAgent；顺序图:UC-06 | US-01 |
| FR-CI-001 | 失败日志分析 | UC-08 | 类:CIRun、CIDebugAgent；顺序图:UC-08 | US-09 |
| FR-CI-002 | 修复步骤建议 | UC-08 | 类:CIRun.debugResult；顺序图:UC-08 | US-09、US-10 |
| FR-CI-003 | 批量失败汇总 | UC-11 | 类:CIRun、工作流WorkflowRun；顺序图:UC-11 | US-13 |
| FR-CHAT-001 | 自然语言提问 | UC-09 | 类:会话ChatSession、消息ChatMessage；顺序图:UC-09 | US-11 |
| FR-CHAT-002 | 工具自动选择与调用 | UC-09、UC-13 | 类:工具调用ToolCall、智能体Agent；顺序图:UC-09、UC-13 | US-11 |
| FR-CHAT-003 | Agent Loop 执行约束 | UC-09 | 类:智能体Agent（maxSteps）、AgentRun；顺序图:UC-09 | US-11 |
| FR-CHAT-004 | 带引用回答 | UC-09 | 类:证据引用Evidence；顺序图:UC-09 | US-11 |
| FR-CHAT-005 | 多轮上下文理解 | UC-09 | 类:ChatSession、ChatMessage；顺序图:UC-09 | US-11 |
| FR-WF-001 | 任务拆解与计划 | UC-14 | 类:PlannerAgent、WorkflowRun.plan；顺序图:UC-14 | US-23 |
| FR-WF-002 | 依赖调度与并行 | UC-14 | 类:任务TaskRun（dependsOn）；顺序图:UC-14 | US-23 |
| FR-WF-003 | 证据缺口与冲突检查 | UC-11 | 类:证据引用Evidence、SynthesisAgent；顺序图:UC-11 | US-13、US-01 |
| FR-WF-004 | 有限重规划 | UC-14 | 状态图:WorkflowRun.计划无效→有限重规划；顺序图:UC-14 | US-23 |
| FR-WF-005 | 结论汇总 | UC-06、UC-11 | 类:SynthesisAgent；顺序图:UC-06、UC-11 | US-01、US-13 |
| FR-WF-006 | 简单问题直连 | UC-14 | 类:PlannerAgent（直连分支）；顺序图:UC-14 | US-23 |
| FR-RAG-001 | 文档解析与结构切分 | UC-02 | 类:知识块KnowledgeChunk；顺序图:UC-02 | US-11 |
| FR-RAG-002 | 混合召回 | UC-09 | 顺序图:UC-09（BM25+向量双路） | US-11 |
| FR-RAG-003 | RRF 融合与 Rerank 重排 | UC-09 | 顺序图:UC-09（RRF→重排） | US-11 |
| FR-RAG-004 | 仓库隔离检索 | UC-02、UC-09 | 类:仓库Repo—知识块（1..*，repo_id 过滤）；顺序图:UC-02、UC-09 | US-11 |
| FR-RAG-005 | 空召回诊断 | UC-09 | 顺序图:UC-09（alt 召回为空） | US-12 |
| FR-RAG-006 | 数据准入控制 | UC-02 | 包:证据与知识（准入标记）；顺序图:UC-02 | US-11 |
| FR-MEM-001 | 上下文预算与渐进压缩 | UC-09 | 类:ChatSession.context；顺序图:UC-09 | US-11 |
| FR-MEM-002 | 历史滚动摘要 | UC-09 | 类:ChatMessage；顺序图:UC-09 | US-11 |
| FR-MEM-003 | 记忆候选与批准 | UC-12 | 类:记忆Memory（status=pending）；顺序图:UC-12 | US-21 |
| FR-MEM-004 | 记忆生命周期管理 | UC-12 | 状态图:Memory.pending→confirmed／revoked；顺序图:UC-12 | US-21 |
| FR-EXT-001 | MCP 工具接入 | UC-13 | 类:工具调用ToolCall；顺序图:UC-13 | US-22 |
| FR-EXT-002 | Skill 流程复用 | UC-14 | 类:WorkflowRun、TaskRun；顺序图:UC-14 | US-23 |
| FR-RPT-001 | 自动周报生成 | UC-15 | 类:动作草稿ActionDraft；顺序图:UC-15 | US-24 |
| FR-RPT-002 | 周报回写知识库 | UC-15 | 类:知识块KnowledgeChunk；顺序图:UC-15 | US-24 |
| FR-SEC-001 | 写操作草稿化 | UC-10 | 类:动作草稿ActionDraft；状态图:ActionDraft；顺序图:UC-10 | US-14 |
| FR-SEC-002 | 权限与规则校验 | UC-10 | 顺序图:UC-10（权限不足 alt） | US-19 |
| FR-SEC-003 | 人工确认与审计 | UC-10 | 类:AuditLog；状态图:ActionDraft.已执行；顺序图:UC-10 | US-15 |
| FR-OBS-001 | 三级运行记录 | UC-16 | 类:AgentRun、TaskRun、ToolCall；顺序图:UC-16 | US-16 |
| FR-OBS-002 | 评测与回归 | UC-16 | 类:ObserverAgent、AgentRun；顺序图:UC-16 | US-25、US-17 |

## 2. 非功能需求 → 用例 → 模型元素（22 条）

| 需求 ID | 需求名称 | 用例编号 | 模型元素 | 用户故事 |
| --- | --- | --- | --- | --- |
| NFR-PERF-001 | 首 token P95 ≤ 2s | UC-09 | 顺序图:UC-09（SSE 流式）；类:ChatMessage | US-18 |
| NFR-PERF-002 | 工作流 P95 ≤ 90s | UC-06、UC-11、UC-14 | 类:WorkflowRun、TaskRun；顺序图:UC-06、UC-11、UC-14 | US-13 |
| NFR-PERF-003 | 120s 超时带阶段性结论 | UC-14 | 状态图:WorkflowRun.已完成(降级)；顺序图:UC-14 | US-23 |
| NFR-PERF-004 | 接口吞吐与水平扩容 | UC-17 | 部署视图（无状态服务）；顺序图:UC-17 | — |
| NFR-REL-001 | 可用性 ≥ 99.5% | UC-17 | 部署视图（探针/重启策略）；顺序图:UC-17 | — |
| NFR-REL-002 | 故障隔离 | UC-02、UC-13、UC-14 | 类:TaskRun（任务失败跳过）、ToolCall；顺序图:UC-02、UC-13、UC-14 | US-20 |
| NFR-REL-003 | 数据一致性 | UC-02 | 类:仓库Repo／Issue（唯一约束）；顺序图:UC-02 | US-03 |
| NFR-REL-004 | 失败可恢复 | UC-14、UC-16 | 类:AgentRun、TaskRun；顺序图:UC-14、UC-16 | US-16 |
| NFR-SEC-001 | 写操作 100% 人工确认 | UC-10 | 状态图:ActionDraft（无已批准＝无写调用）；顺序图:UC-10 | US-14 |
| NFR-SEC-002 | 基于角色的访问控制 | UC-01、UC-10 | 类:ActionDraft.requestedBy、AuditLog.actor；顺序图:UC-01、UC-10 | US-19 |
| NFR-SEC-003 | 凭据加密与日志脱敏 | UC-01、UC-12 | 类:仓库Repo.credentialsRef；顺序图:UC-01、UC-12 | US-04 |
| NFR-SEC-004 | 审计不可篡改 | UC-10 | 类:审计记录AuditLog；顺序图:UC-10 | US-15 |
| NFR-SEC-005 | 提示注入防护 | UC-09 | 顺序图:UC-09（外部内容按数据处理） | US-11 |
| NFR-SEC-006 | 限流与配额 | UC-02、UC-09 | 接口层（CIR-002 错误码）；顺序图:UC-02、UC-09 | — |
| NFR-MAINT-001 | 工具/Agent/数据源插件化 | UC-13、UC-14 | 类:智能体Agent（抽象）＋6 子类；顺序图:UC-13、UC-14 | US-22 |
| NFR-MAINT-002 | 配置外部化 | UC-14、UC-17 | 部署视图（环境变量/配置文件）；顺序图:UC-14、UC-17 | — |
| NFR-MAINT-003 | 分层与模块化 | UC-17 | 包:智能体与工作流／写操作与审计；顺序图:UC-17 | — |
| NFR-MAINT-004 | 自动化测试覆盖 | UC-16 | 类:ObserverAgent；顺序图:UC-16 | US-25 |
| NFR-PORT-001 | 容器化一键部署 | UC-17 | 部署视图（docker-compose）；顺序图:UC-17 | US-26 |
| NFR-PORT-002 | 模型可替换 | UC-09 | 次参与者:大模型服务（OpenAI 兼容）；顺序图:UC-09 | — |
| NFR-PORT-003 | 浏览器兼容 | UC-03、UC-04、UC-07、UC-09 | 前端视图（三栏布局）；顺序图:UC-03、UC-04、UC-07、UC-09 | — |
| NFR-PORT-004 | 生产可迁移 K8s | UC-17 | 部署视图（无状态+PVC）；顺序图:UC-17 | US-26 |

## 3. 界面 / 接口 / 数据需求（22 条）

| 需求 ID | 需求名称 | 用例编号 | 模型元素 |
| --- | --- | --- | --- |
| UI-001 | 三栏布局 | UC-03、UC-09 | 前端视图 |
| UI-002 | 工作流计划与执行可视化 | UC-14 | 类:WorkflowRun、TaskRun |
| UI-003 | 流式回答与工具状态 | UC-09 | 顺序图:UC-09；类:ChatMessage |
| UI-004 | 证据引用可点击跳转 | UC-06、UC-09 | 类:证据引用Evidence |
| UI-005 | 草稿确认弹窗 | UC-10 | 类:ActionDraft |
| UI-006 | 仓库与筛选交互 | UC-03、UC-04 | 类:Repo、Issue |
| UI-007 | 异常状态提示 | UC-02、UC-08 | 状态图:WorkflowRun.已失败 |
| SIR-001 | GitHub REST API | UC-01、UC-02、UC-05、UC-06、UC-08、UC-10 | 次参与者:GitHub API |
| SIR-002 | 大模型接口 | UC-05、UC-06、UC-08、UC-09 | 次参与者:大模型服务 |
| SIR-003 | Embedding/Rerank 服务 | UC-02、UC-09 | 顺序图:UC-09 |
| SIR-004 | MCP Server | UC-13 | 次参与者:MCP Server |
| SIR-005 | PostgreSQL/Milvus/Redis | UC-02、UC-09、UC-10 | 存储节点（DataStore） |
| CIR-001 | HTTPS + SSE 流式 | UC-09、UC-14 | 顺序图:UC-09 |
| CIR-002 | HTTPS REST/JSON | UC-03、UC-04、UC-05、UC-06、UC-08、UC-10 | 接口层 |
| CIR-003 | 令牌鉴权 | UC-01、UC-10 | 顺序图:UC-10（权限校验） |
| CIR-004 | 断线重连恢复 | UC-09、UC-14 | 状态图:WorkflowRun（可回放） |
| DR-001 | 仓库/Issue/PR/CI 结构化存储 | UC-02 | 类:Repo、Issue、PullRequest、CIRun |
| DR-002 | 会话与三级运行记录 | UC-09、UC-14 | 类:ChatSession、ChatMessage、AgentRun |
| DR-003 | 知识块与向量索引 | UC-02、UC-09 | 类:KnowledgeChunk |
| DR-004 | 草稿、审计与记忆 | UC-10、UC-12 | 类:ActionDraft、AuditLog、Memory |
| DR-005 | 元数据与版本标识 | UC-09、UC-12 | 类:Evidence（来源/版本/时间） |
| DR-006 | 持久化与备份 | UC-17 | 部署视图（数据卷） |

## 4. 用例 → 用户故事反查（26 条）

| 用例 | 覆盖的用户故事（Issue） |
| --- | --- |
| UC-01 | US-04（#4） |
| UC-02 | US-03（#3）、US-20（#20，部分结果可用性） |
| UC-03 | US-05（#5） |
| UC-04 | US-06（#6） |
| UC-05 | US-07（#7）、US-08（#8） |
| UC-06 | US-01（#1）、US-09（#9，CI 结果作为输入） |
| UC-07 | US-02（#2） |
| UC-08 | US-09（#9）、US-10（#10） |
| UC-09 | US-11（#11）、US-12（#12）、US-18（#18） |
| UC-10 | US-14（#14）、US-15（#15）、US-19（#19） |
| UC-11 | US-13（#13） |
| UC-12 | US-21（#22） |
| UC-13 | US-22（#23） |
| UC-14 | US-23（#24） |
| UC-15 | US-24（#25） |
| UC-16 | US-16（#16）、US-17（#17）、US-25（#26） |
| UC-17 | US-26（#27） |

## 5. 一致性自检

| 检查项 | 结果 |
| --- | --- |
| 45 条 FR 是否全部有用例 | 覆盖 45/45 |
| 22 条 NFR 是否全部有用例或部署视图承载 | 覆盖 22/22 |
| 17 个用例是否都有模型元素 | 覆盖 17/17（含 2 张状态图；17 个用例各一张顺序图） |
| 是否存在「有用例无需求」 | 无（用例均由 SRS 需求反推） |
| 是否存在「有需求无用例」 | 无 |
| 已知冲突 | 无。UC-06 只出建议不写入，写操作统一走 UC-10，与 FR-SEC-001 一致 |
