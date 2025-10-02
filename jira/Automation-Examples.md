# 自动化与 JQL 示例 (Automation Examples)

> 下面示例基于 Jira Cloud Automation，可按需裁剪。目标：降低手工状态维护成本，提升透明度。

---
## 1. 自动创建标准子任务
- 触发：当 Issue 创建，类型 = Story，且标签包含 `backend` 或 `fullstack`
- 条件：Story Points 不为空
- 动作：创建子任务列表：
  1. 设计评审 (Owner=Tech Lead)
  2. 接口开发
  3. 单元测试
  4. Code Review 准备

伪配置：
```
TRIGGER: Issue Created (if issuetype = Story AND labels contains backend)
ACTIONS:
  Create Sub-task: 设计评审
  Create Sub-task: 接口开发
  Create Sub-task: 单元测试
  Create Sub-task: Code Review 准备
```

## 2. 自动 Flag 超期任务
- 触发：每天 09:00 定时
- 条件：status in ("In Progress","In Review") AND dueDate < now() AND resolution = EMPTY
- 动作：添加 Flag；添加评论："任务已超期，请更新状态或调整截止日期"

JQL：
```
project = TEAM AND status in ("In Progress","In Review") AND duedate < now() AND resolution = EMPTY
```

## 3. 完成所有子任务时自动完成父任务
- 触发：子任务状态变更
- 条件：父任务类型 in (Story, Task) AND 所有子任务状态=Done
- 动作：转换父任务状态 → In Review（或 Done，视团队策略）

逻辑伪代码：
```
IF {{issue.parent.subtasks.match(status != "Done").size}} = 0 THEN Transition Parent to In Review
```

## 4. 自动同步 Epic 进度字段
- 触发：Story 状态更新
- 动作：计算该 Epic 下完成的 Story Points / 总 Story Points，写入 Epic 自定义字段 `Progress %`

伪表达式：
```
completed = sum(epic.stories.where(status = Done).storyPoints)
all = sum(epic.stories.storyPoints)
percentage = (completed / all) * 100
```

## 5. 新建高优先级 Bug 提醒
- 触发：Issue 创建
- 条件：issuetype = Bug AND priority in (High, Highest)
- 动作：发送 Slack / 邮件通知；添加评论 @Owner

## 6. 状态长时间未更新提醒
- 触发：每天 10:00
- 条件：status in ("In Progress","In Review") AND updated < -3d
- 动作：添加评论提示："超过 3 天未更新，请确认是否阻塞"

JQL：
```
project = TEAM AND status in ("In Progress","In Review") AND updated < -3d
```

## 7. Story Points 汇总校验
- 触发：Sprint 开始
- 条件：Sprint 内所有 Story 有 Story Points，未估算列表写入日志/通知
- 动作：发送通知给 Owner

伪描述：
```
FOR each Story in openSprint WHERE storyPoints is EMPTY -> list into notification
```

## 8. 部署完成自动添加 Release Note 草稿
- 触发：部署流水线 Webhook 调用（外部触发）
- 动作：查询过去 7 天 Done 的 Story/Bug，生成 Markdown 片段并写入 Confluence 或 Changelog Issue 描述

示例生成格式：
```
### Added
- STORY-12: 标签功能

### Fixed
- BUG-91: 拖拽卡片 500 错误
```

## 9. 常用 JQL 速查
| 场景 | JQL |
|------|-----|
| 当前未估算的 Story | project = TEAM AND issuetype = Story AND "Story Points" is EMPTY AND Sprint in openSprints() |
| 最近 14 天重新打开的 Bug | project = TEAM AND issuetype = Bug AND status changed TO "In Progress" AFTER -14d |
| 过去 30 天完成的 Epic | project = TEAM AND issuetype = Epic AND status = Done AND resolved >= -30d |
| 组件维度查看进行中 | project = TEAM AND component = auth AND status in ("In Progress","In Review") |
| 某成员的 Blocked 任务 | assignee = user.name AND status = Blocked |

## 10. 性能建议
- 规则数量控制 < 25（减少处理延迟）
- 使用 JQL 过滤精准触发，避免“全部 Issue”执行
- 合并通知（如批量提醒），减少噪音

## 11. 落地先后顺序（建议）
| 阶段 | 规则 | 价值 |
|------|------|------|
| Phase 1 | 子任务模版 + Flag 超期 | 降低遗漏 & 强化节奏 |
| Phase 2 | Epic 进度同步 + 未更新提醒 | 透明度提升 |
| Phase 3 | Release Note 生成 | 运营效率提升 |

> 可以根据团队工具栈引入二次集成（如 CI、监控平台）。
