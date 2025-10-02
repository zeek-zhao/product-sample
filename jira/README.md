# Jira 产品开发流程示例 (Sample)

本目录提供一个端到端的 Jira 驱动产品开发流程示例，包含：

- 示例 PRD（`PRD-demo.md`）
- Jira 工作流与实践说明（`Jira-Workflow.md`）
- 常用 Issue 模板（`Issue-Templates/`）
- 自动化与 JQL 示例（`Automation-Examples.md`）

> 目标：帮助快速落地一套“从想法到发布”可执行的轻量研发流程示例，可直接复制到你的团队中做裁剪。

---
## 1. 场景假设
我们以一个“团队任务协作 SaaS”产品的 MVP 版本为例：核心功能包括：
1. 用户注册 / 登录
2. 团队与成员管理
3. 任务（Task）创建、指派、标签、截止时间
4. 看板视图与列表视图
5. 基础统计（进行中、已完成任务数）

---
## 2. 推荐文件阅读顺序
1. `PRD-demo.md`：理解业务背景、范围与需求列表
2. `Jira-Workflow.md`：了解 Issue 类型、状态流转、估算与度量
3. `Issue-Templates/`：复制模板建立团队规范
4. `Automation-Examples.md`：使用自动化减少手工管理成本

---
## 3. Jira 配置快速指引
| 配置项 | 建议 | 说明 |
|--------|------|------|
| 项目类型 | Scrum / Kanban (推荐 Scrum) | 支持 Sprint 度量迭代进展 |
| Issue 类型 | Epic / Story / Task / Bug / Sub-task | 角色清晰、层级管理需求 |
| 工作流列 | Backlog → Ready → In Progress → In Review → Done | 对应状态详见 `Jira-Workflow.md` |
| 字段建议 | Story Points, Priority, Assignee, Labels, Due date | 支撑计划、统计与筛选 |
| 看板泳道 | 按 Epic 或 Assignee | 便于聚焦重大特性或个人负载 |
| 组件 (Components) | auth, team, task, board, analytics | 用于模块维度统计 & 归类 |

---
## 4. 度量指标（可选）
| 维度 | 指标 | 说明 |
|------|------|------|
| 交付 | Sprint Velocity | 已完成 Story Points 总和 |
| 质量 | Bug Escape Rate | 线上发现 Bug / 总 Bug |
| 流程 | Lead Time | 从需求进入 Ready 到 Done 的时间 |
| 流程 | Cycle Time | 开发开始到完成的时间 |
| 需求结构 | Epic 完成率 | 已完成 Stories / Epic 内总 Stories |

---
## 5. 如何使用本示例
1. 复制本目录到你的知识库或项目仓库
2. 根据团队实际添加/删除字段：例如是否需要 Severity、Environment
3. 在 Jira 中创建对应 Issue 类型与工作流（可先用默认再迭代）
4. 导入模板 & 自动化规则
5. 运行 1~2 个 Sprint 后，用数据（Velocity / Cycle Time）反向优化流程

---
## 6. 后续可扩展方向
- 增加发布变更日志 (`CHANGELOG.md`) 自动生成策略
- 引入 QA 测试用例模板 / 测试矩阵
- 增加 OKR 映射：Epic ↔ KR
- 增加基于 JQL 的周报自动摘要脚本

---
## 7. 目录结构说明
```
jira-sample/
  README.md                # 入口说明
  PRD-demo.md              # 示例产品需求文档
  Jira-Workflow.md         # Jira 工作流与规范
  Automation-Examples.md   # 自动化与 JQL 示例
  Issue-Templates/
    Epic.md
    Story.md
    Task.md
    Bug.md
    Sub-task.md
```

---
## 8. 快速开始（最小实践）
如果你只想 30 分钟内跑起来：
1. 先建 Epic："MVP 核心功能"，拆 6~8 个 Story（参考 PRD）
2. Sprint 1 规划 20~30 点（根据团队历史或先试探）
3. 建立: Ready 入口标准 (需求澄清+验收标准) & Done 退出标准 (上线+无阻塞 Bug)
4. 每日站会围绕：昨天完成/今天计划/阻塞
5. Sprint 结束产出：燃尽图回顾 + 回顾会（改进 1~2 点即可）

> 有任何需要补充的场景，欢迎继续提出，我可以帮你扩展。
