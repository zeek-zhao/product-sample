# 角色职责矩阵 (RACI Matrix)

> 用于澄清各阶段/活动中不同角色的参与方式。R=Responsible 直接执行；A=Accountable 最终负责；C=Consult 咨询；I=Informed 被通知。

## 1. 角色定义
| 角色 | 描述 |
|------|------|
| PM (Product Manager) | 负责需求探索、定义、优先级与价值验证 |
| PD (Product Designer) | 负责交互、视觉与体验一致性 |
| Eng (Engineer) | 包含前后端 / 移动端开发执行 |
| Eng Lead | 技术方案、风险控制、架构决策 |
| QA | 测试策略与质量保障 |
| Data | 指标体系、埋点审核与分析支持 |
| DevOps / Platform | 构建、部署、监控、扩展性 |
| CS / Support | 用户反馈收集与问题响应 |
| Sales / BD | 商务需求与客户输入 |
| Exec / Leadership | 战略方向与资源支持 |

## 2. 阶段级矩阵 (High-level)
| 活动 / 阶段 | PM | PD | Eng | Eng Lead | QA | Data | DevOps | CS | Sales | Exec |
|--------------|----|----|-----|----------|----|------|--------|----|-------|------|
| 战略/OKR 对齐 | A | C | I | C | I | C | I | I | C | R |
| 机会评估 | R | C | I | C | I | C | I | C | C | I |
| 用户/数据调研 | R | C | I | I | I | C | I | C | C | I |
| 需求定义 (PRD) | A | C | C | C | C | C | I | C | C | I |
| UX 设计 | C | A | C | C | I | I | I | C | I | I |
| 技术方案评审 | C | C | R | A | C | I | C | I | I | I |
| 任务拆分 & 估算 | C | I | R | A | C | I | I | I | I | I |
| 开发实现 | I | I | R | A | C | I | C | I | I | I |
| 测试计划 & 执行 | C | I | C | C | A | I | I | I | I | I |
| 性能与安全检查 | I | I | R | A | C | I | C | I | I | I |
| 发布准备 (Release Note) | R | C | C | C | C | C | C | C | I | I |
| 部署 & 监控 | I | I | C | C | C | I | A | I | I | I |
| 数据分析 & 指标回顾 | R | I | I | I | C | A | I | C | C | I |
| 用户反馈收集 | C | C | I | I | I | I | I | R | C | I |
| 版本复盘 | A | C | C | C | C | C | C | C | C | I |
| 迭代优先级排序 | A | C | C | C | C | C | I | C | C | I |

## 3. 精细活动 (Detailed Activities)
| 活动 | R | A | C | I |
|------|---|---|---|---|
| 假设列表建立 | PM | PM | Data/PD | Eng |
| 原型可用性测试 | PD | PD | PM | Eng/QA |
| 埋点方案审核 | PM/Data | Data | Eng/PD | QA |
| 风险登记维护 | PM | PM | Eng Lead | Exec |
| 代码 Review | Eng | Eng Lead | PM/QA | - |
| 性能压测 | Eng | Eng Lead | DevOps | PM |
| 灰度策略配置 | DevOps | Eng Lead | PM | QA |
| 生产告警响应 | Eng | Eng Lead | DevOps | PM/QA |
| Retro 行动项跟踪 | PM | PM | Eng Lead/QA | Exec |

## 4. 调整建议
- 若团队规模小（<6 人），可合并：PM=PD，Eng Lead=Eng，Data 暂缺由 PM 记录核心指标。
- 成熟后再增加：安全负责人 (Security Champion)、架构委员会 (Architecture Review Board)。

## 5. 使用方法
1. 在启动会过一遍矩阵，确保理解与认同。
2. 对存在模糊或重叠的格子标记并讨论调整。
3. 每季度或大版本复查一次是否需要演进。

## 6. 变更记录
| 版本 | 日期 | 说明 | 作者 |
|------|------|------|------|
| v0.1 | 2025-10-02 | 初始版本 |  |

> 建议与 `Product-Development-Process.md` 配合，清晰对齐角色参与阶段。
