# models/ · 分析模型源文件

本目录存放 DevFlow AI 的分析模型**源文件**（PlantUML）。图是产物，源文件才是真相：改模型改这里，然后重新生成图片。

## 文件清单

| 源文件 | 类型 | 对应图 | 对应用例 / 对象 |
| --- | --- | --- | --- |
| `use-case.puml` | 用例图 | `docs/images/用例图.png` | UC-01 ～ UC-17 |
| `class-diagram.puml` | 类图 | `docs/images/类图.png` | 全领域对象（5 个包） |
| `state-action-draft.puml` | 状态图 | `docs/images/状态图-ActionDraft.png` | 动作草稿（写操作安全边界） |
| `state-workflow-run.puml` | 状态图 | `docs/images/状态图-WorkflowRun.png` | 工作流运行 |
| `sequence-uc01-repo-onboard.puml` | 顺序图 | `docs/images/顺序图-UC01-接入仓库.png` | UC-01 接入仓库 |
| `sequence-uc02-repo-sync.puml` | 顺序图 | `docs/images/顺序图-UC02-同步仓库数据.png` | UC-02 同步仓库数据 |
| `sequence-uc03-repo-health.puml` | 顺序图 | `docs/images/顺序图-UC03-仓库健康总览.png` | UC-03 查看仓库健康总览 |
| `sequence-uc04-repo-filter.puml` | 顺序图 | `docs/images/顺序图-UC04-待处理项筛选.png` | UC-04 按条件查看待处理项 |
| `sequence-uc05-issue-triage.puml` | 顺序图 | `docs/images/顺序图-UC05-Issue分诊.png` | UC-05 对 Issue 做智能分诊 |
| `sequence-uc06-pr-review.puml` | 顺序图 | `docs/images/顺序图-UC06-PR合入建议.png` | UC-06 生成 PR 合入建议 |
| `sequence-uc07-pr-diff.puml` | 顺序图 | `docs/images/顺序图-UC07-PR改动范围.png` | UC-07 查看 PR 改动范围 |
| `sequence-uc08-ci-debug.puml` | 顺序图 | `docs/images/顺序图-UC08-CI排障.png` | UC-08 定位 CI 失败步骤 |
| `sequence-uc09-rag-qa.puml` | 顺序图 | `docs/images/顺序图-UC09-规范问答.png` | UC-09 查询仓库规范并核对出处 |
| `sequence-uc10-draft-confirm.puml` | 顺序图 | `docs/images/顺序图-UC10-草稿确认.png` | UC-10 预览并确认写操作草稿 |
| `sequence-uc11-release-risk.puml` | 顺序图 | `docs/images/顺序图-UC11-发布风险汇总.png` | UC-11 汇总发布风险与分歧 |
| `sequence-uc12-memory-admin.puml` | 顺序图 | `docs/images/顺序图-UC12-跨会话经验管理.png` | UC-12 管理跨会话经验 |
| `sequence-uc13-mcp-tools.puml` | 顺序图 | `docs/images/顺序图-UC13-外部工具接入.png` | UC-13 接入外部工具 |
| `sequence-uc14-workflow-run.puml` | 顺序图 | `docs/images/顺序图-UC14-可复用流程执行.png` | UC-14 配置并执行可复用流程 |
| `sequence-uc15-weekly-report.puml` | 顺序图 | `docs/images/顺序图-UC15-研发周报.png` | UC-15 生成并沉淀研发周报 |
| `sequence-uc16-eval.puml` | 顺序图 | `docs/images/顺序图-UC16-回归评测.png` | UC-16 执行平台回归评测 |
| `sequence-uc17-deploy.puml` | 顺序图 | `docs/images/顺序图-UC17-部署维护.png` | UC-17 部署和维护平台 |

## 怎么改、怎么重新生成

1. 只改 `.puml`，不要手工 P 图（手工图无法再生成，评审时说不清来源）。
2. 生成图片（任选其一）：

```bash
# A. 本地 PlantUML（需要 Java）
plantuml -tpng *.puml -o ../docs/images

# B. 在线渲染（无需 Java，注意替换文件名）
curl -X POST -H "Content-Type: text/plain" -H "User-Agent: devflow-ai" \
     --data-binary @use-case.puml https://kroki.io/plantuml/png -o ../docs/images/用例图.png

# C. VS Code 装 PlantUML 插件，Alt+D 预览后导出 PNG
```

3. 图变了，记得同步：`docs/DevFlow-AI-分析模型.md` 的对应表、`docs/DevFlow-AI-需求追溯矩阵.md` 的「模型元素」列。
4. 提交时源文件与图片放在同一个 PR 里，避免出现「图新源旧」。

## 命名约定

- 用例图：`use-case.puml`
- 类图：`class-diagram.puml`
- 状态图：`state-<对象>.puml`
- 顺序图：`sequence-<用例编号>-<短名>.puml`（**必须带用例编号**，方便和用例规格说明对上）

## 图内约定

- 中文类名后用英文名标注实体，如 `仓库Repo`，与数据库表名 `repo` 对应。
- 关联线一律标多重性（`1`、`0..1`、`1..*`、`0..*`）。
- 状态图遵守：初态一个、终态明确、除终态外每个状态都要有出路。
- 顺序图遵守：数据库/向量库只被调用，不主动发起；每个调用箭头配返回箭头。
