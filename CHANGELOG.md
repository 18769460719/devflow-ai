# 变更记录 CHANGELOG

本文件记录**需求基线**与**交付物**的变化。需求类改动必须与本文件同步（规则见 `CONTRIBUTING.md`）。
格式：`版本 - 日期`，条目按「新增 / 修改 / 修复」分组，每条注明需求编号或 PR 号。

## [v1.0] - 2026-12-04

首轮评审通过的需求基线：SRS v1.0 + 用例规格 + 分析模型 + 追溯矩阵。

### 新增

- 需求文档：`docs/DevFlow-AI-软件需求规格说明书SRS.md`
  - 功能需求 45 条（`FR-SYNC` 4 / `FR-REPO` 2 / `FR-ISSUE` 3 / `FR-PR` 3 / `FR-CI` 3 / `FR-CHAT` 5 / `FR-WF` 6 / `FR-RAG` 6 / `FR-MEM` 4 / `FR-EXT` 2 / `FR-RPT` 2 / `FR-SEC` 3 / `FR-OBS` 2）
  - 非功能需求 22 条（`NFR-PERF` 4 / `NFR-REL` 4 / `NFR-SEC` 6 / `NFR-MAINT` 4 / `NFR-PORT` 4）
  - 界面与接口需求 16 条（`UI` / `SIR` / `CIR`）、数据需求 6 条（`DR`）
- 用例：`docs/DevFlow-AI-用例规格说明.md`，17 个用例（`UC-01` ～ `UC-17`），含主流程与备选/异常流程
- 分析模型：`docs/DevFlow-AI-分析模型.md` + `models/` 21 个 PlantUML 源文件
  - 用例图 1 张、类图 1 张（5 个包、23 个类，含 1 个抽象类与 6 个子类）、状态图 2 张（ActionDraft、WorkflowRun）、顺序图 17 张（UC-01 ～ UC-17，一用例一图）
- 追溯矩阵：`docs/DevFlow-AI-需求追溯矩阵.md`，三列（需求 ID ↔ 用例编号 ↔ 模型元素），覆盖 45 条 FR + 22 条 NFR + 22 条界面/接口/数据需求
- 变更通道：`CONTRIBUTING.md`、`.github/ISSUE_TEMPLATE/`（用户故事 / 需求变更 / 缺陷）、`.github/PULL_REQUEST_TEMPLATE.md`
- 用户故事：26 条（`US-01` ～ `US-26`，对应 Issue #1 ～ #27），均带 Given/When/Then 验收标准与调研证据

### 修改

- SRS 第 7.3 节「需求追踪矩阵」：由「需求→设计模块→验收方式」升级为「需求→用例编号→模型元素→验收方式」
- SRS 新增「版本记录」章节与「附录 B 用例编号索引」
- `README.md`：补充文档索引与当前检查点状态

### 说明

- 本版本不包含任何实现代码，属纯需求/设计文档基线。
- 已知待办：`US-21` ～ `US-26`（Issue #22 ～ #27）的负责人待指派。

## [未发布]

- 待补：第 5 课检查点后的模型增补（如需补充活动图/部署图，另开 Issue）
