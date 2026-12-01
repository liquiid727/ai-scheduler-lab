# 06 Controller 与生产化 TODO

目标：把关键能力提升为可运行、可观测、可恢复的调度平台。

- [ ] 定义 `AITask` 和 `AIWorkflow` CRD 的 Spec、Status 和 Conditions。
- [ ] 实现 Controller 的 Reconcile、幂等创建、状态更新和最终清理。
- [ ] 对比业务调度器与 Controller 的职责边界并写入架构文档。
- [ ] 增加 Prometheus 指标：队列深度、调度延迟、运行时长、重试数和资源利用率。
- [ ] 增加审计日志、任务追踪 ID、结构化事件和基础告警。
- [ ] 演练 API Server、Redis、数据库、Scheduler、Watcher 重启。
- [ ] 演练 Pod 被删除、节点失联、Job 创建响应丢失和重复 Reconcile。
- [ ] 完成 RBAC、租户隔离、限流、敏感信息保护和资源成本统计。
- [ ] 编写从零启动、提交任务、观察日志、取消任务和清理环境的演示脚本。

验收：系统在关键组件重启和事件重复/乱序下可恢复；指标和日志能够解释一次完整任务链路。
