# Jira 工作流与实践说明

> 适用于本示例“团队任务协作 SaaS”产品的轻量 Scrum 工作方式。

---
## 1. Issue 类型定义
| 类型 | 用途 | 典型字段 | 说明 |
|------|------|----------|------|
| Epic | 表达一组业务能力/主题 | 名称、描述、目标、标签 | 拆分成多个 Story；周期 2~8 周 |
| Story | 用户价值驱动的功能需求 | 标题、描述(用户故事+AC)、Story Points、Epic 链接 | 可在一个 Sprint 内完成 |
| Task | 技术/运营等非用户直观价值工作 | 标题、描述、Assignee | 不一定属于某个 Epic |
| Bug | 缺陷修复 | 标题、描述、重现步骤、严重级别 | 可转 Story 若需较大改动 |
| Sub-task | 拆分 Story/Task 的执行步骤 | 标题、Assignee、预计耗时 | 不直接计入 Velocity（可选） |

可选补充类型：Spike（调研）——如早期不稳定可用 Task 替代。

---
## 2. 工作流状态 (Workflow)
统一状态机：
```
Backlog → Ready → In Progress → In Review → Done
              ↑               ↓
            Blocked ←──────────
```
说明：
- Backlog：尚未明确优先级/范围
- Ready：满足 DoR，等待开始
- In Progress：开发/实现中
- In Review：代码 Review / 功能验收 / 测试中
- Blocked：被依赖或外部因素阻塞（应每日跟踪）
- Done：验收通过，已合并 & 部署（或进入主干）

看板列与状态一一对应；Blocked 以 Flag 或特殊泳道呈现。

---
## 3. DoR / DoD
| 项目 | Ready (DoR) | Done (DoD) |
|------|-------------|------------|
| Story | 1) 有明确用户价值；2) 验收标准（AC）；3) 估算完成；4) 无关键外部依赖 | 1) AC 全部通过；2) 无高优先级未解决缺陷；3) 代码合并主干；4) 必要日志/监控埋点完成 |
| Bug | 1) 重现步骤/环境清晰；2) 期望行为明确 | 1) 复测通过；2) 无回归；3) 关键原因记录 |
| Task | 1) 目标明确；2) 预期产出说明 | 1) 产出可访问；2) 若影响用户需已通知 |

---
## 4. 估算 (Estimation)
- 仅对 Story 做 Story Points 估算（参考 Fibonacci：1,2,3,5,8,13）
- >8 需拆分；13 暂缓进入 Sprint
- Sub-task 若需跟踪耗时可记录 Remaining Estimate（不计入 Velocity）

---
## 5. Sprint 节奏（示例）
| 活动 | 时间 | 目标 | 产出 |
|------|------|------|------|
| Sprint Planning | 周一上午 | 确认目标与范围 | Sprint Goal, 承诺的 Stories |
| Daily Standup | 每日 10:00 | 对齐进展 / 阻塞 | 更新状态，记录 Blocked |
| Backlog Refinement | 周三 | 预估+澄清未来 1~2 Sprint 需求 | Ready 的 Story 列表 |
| Review & Demo | Sprint 最后半天 | 展示完成价值 | 已完成 Story 演示 |
| Retrospective | 紧接 Review | 优化流程 | 1~2 个改进行动 |

---
## 6. 标签 (Labels) 与组件 (Components)
| 维度 | 用法 | 示例 |
|------|------|------|
| Labels | 临时/交叉属性 | performance, urgent, ux, security |
| Components | 稳定模块分类 | auth, task, board, analytics |

Labels 不宜超过 15 个常用核心；Components 支撑统计报表。

---
## 7. JQL 示例
| 目的 | JQL |
|------|-----|
| 查看本 Sprint 未完成的 Story | project = TEAM AND issuetype = Story AND Sprint in openSprints() AND status != Done |
| 本周新增的 Bug | project = TEAM AND issuetype = Bug AND created >= -7d |
| 已被 Flag 的任务 | project = TEAM AND Flagged = Impediment |
| 某 Epic 下尚未完成 | "Epic Link" = EPIC-123 AND status != Done |
| 过去 30 天完成的高优先级 | project = TEAM AND priority in (High, Highest) AND status = Done AND resolved >= -30d |

---
## 8. Dashboard 建议组件
- Sprint Burndown（燃尽图）
- Assigned to Me (快速聚焦)
- Created vs. Resolved（节奏健康度）
- Two Dimensional Filter（按组件 × 状态）
- Average Age of Issues（发现积压）

---
## 9. 常见反模式 & 纠正
| 反模式 | 影响 | 纠正 |
|--------|------|------|
| 过多在 Blocked 停留 | 交付节奏失真 | 每日站会优先过一遍 Blocked，必要时调整范围 |
| Story 大而泛 | 估算困难 / 延迟 | 拆分到 1 Sprint 内可交付用户价值 |
| 在 Review 堵塞 | 吞吐下降 | 设定最大 WIP；优先 Review 而非拉新任务 |
| Bug 不写重现步骤 | 难以验证 | 明确模板 + 未达 DoR 不进入 Sprint |
| 无清晰 Done 标准 | 质量不可控 | DoD 固化于工作流 & 回顾中检查 |

---
## 10. WIP 限制（可选）
| 列 | WIP 上限 | 说明 |
|----|----------|------|
| In Progress | 5 | 控制并行，促进完成 |
| In Review | 4 | 避免评审堆积 |

超过上限 → 看板提示并在站会讨论。

---
## 11. 数据追踪 (Metrics)
| 指标 | 说明 | 改进信号 |
|------|------|----------|
| Velocity 稳定性 | 最近 5 个 Sprint 点数标准差 | 高波动：拆分 & 估算策略需改进 |
| Spillover Rate | 未完成点数 / 承诺点数 | >30%：规划或中途插入异常 |
| Cycle Time | Ready→Done 平均时间 | 上升：瓶颈列或 WIP 超标 |
| Blocked Time | Blocked 总小时 / Issue 数 | 高：依赖管理不足 |

---
## 12. 权限 & 角色（最小）
| 角色 | 权限 |
|------|------|
| Owner | 管理成员、配置工作流、创建 Sprint |
| Member | 创建/编辑 Issue、拖拽状态 |
| Viewer (可选) | 只读浏览 |

---
## 13. 版本标签 (Release Tagging)
- 分支策略：main（稳定） + feature/* + hotfix/*
- 每次发布：创建 Git Tag `vX.Y.Z`，生成变更摘要（参考 PRD 附录格式）

---
## 14. 最佳实践速查
| 场景 | 建议 |
|------|------|
| 需求不清是否进 Sprint | 否，先 Refinement 达成 DoR |
| Story 做到一半有新高优先级插入 | 评估影响→必要时中止当前 Story（记录原因） |
| 估算分歧大 | 讨论理解差异→采用最大值或重新拆分 |
| Review 堵塞 | 降低并行开发；建立“先 Review 后开发”文化 |

> 可结合 `Automation-Examples.md` 进一步提升效率。
