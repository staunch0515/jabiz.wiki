# 平台

> 自动生成自分支 `1.3/platform`。

## 概览

- [ROADMAP](Platform-ROADMAP)

## design

- [00 平台总览](Platform-design-00-overview)
- [01 分层：纯 Java 核心层 与 响应式运行时层](Platform-design-01-core-vs-runtime)
- [02 元模型](Platform-design-02-metamodel)
- [03 数据视图（Dataset）](Platform-design-03-dataset)
- [04 只追加的双时态模型](Platform-design-04-temporal-append-only)
- [05 SQL 模板](Platform-design-05-sql-template)
- [06 流程引擎](Platform-design-06-process)
- [07 质量保障](Platform-design-07-quality)
- [08 来自 golden 的经验](Platform-design-08-golden-lessons)
- [09 已确认的设计决策](Platform-design-09-decisions)
- [10 安全](Platform-design-10-security)
- [11 账本、事件、审计、定时任务](Platform-design-11-ledger-events-jobs)
- [12 前端](Platform-design-12-frontend)
- [13 可观测性与运行](Platform-design-13-observability-ops)
- [14 文件存储](Platform-design-14-files)
- [15 公开只读访问](Platform-design-15-public-access)
- [16 内容编辑能力](Platform-design-16-content-authoring)
- [17 平台与应用：分支、模块、部署](Platform-design-17-apps-and-branches)
- [18 编号、审批、职责分离、任务与通知](Platform-design-18-numbering-approvals-tasks)
- [19 报表：时点运行、导出与存档](Platform-design-19-reports)
- [20 导入](Platform-design-20-imports)
- [21 审计、防篡改与保留](Platform-design-21-audit-retention)
- [22 单据：版式、确定性 PDF、签发存档与发送](Platform-design-22-documents)
- [23 首发配置：一个配置文件，启动即完成首发初始化](Platform-design-23-first-launch)

## guide

- [给应用加自己的后台页面（扩展）](Platform-guide-admin-extension)
- [应用自有的前端与 PWA](Platform-guide-app-spa)
- [首发配置：运维指南](Platform-guide-first-launch)
- [密钥轮换手册（决策 D78）](Platform-guide-key-rotation)
- [教程：新增一个业务对象](Platform-guide-new-business-object)
- [jabiz 平台功能清单（供整理需求使用）](Platform-guide-platform-features)
- [平台运维要点](Platform-guide-platform-operations)
- [快速开始](Platform-guide-quickstart)
- [版本线的日常操作](Platform-guide-version-lines)
- [把文档发布到 GitHub Wiki](Platform-guide-wiki)

## perf

- [16o 热门订单的压测：准入开与关（决策 D45）](Platform-perf-phase-16o-admission)
- [16p 每个事务的语句数与发货的吞吐：16p-1、16p-2 前后（决策 D46）](Platform-perf-phase-16p-statements)
