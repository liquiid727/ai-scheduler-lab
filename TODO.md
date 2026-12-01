# 项目总 TODO

> 状态：`[ ]` 未开始，`[-]` 进行中，`[x]` 已完成。优先级：`P0` 闭环必需，`P1` 重要能力，`P2` 增强项。

## 当前主线：先跑通最小闭环

- [ ] P0 初始化 Go module、配置加载、结构化日志和错误码。
- [ ] P0 定义任务领域模型、状态枚举和合法状态迁移。
- [ ] P0 完成 `POST /tasks`、`GET /tasks/{id}`、取消任务和查询日志 API 契约。
- [ ] P0 用 PostgreSQL 保存任务、尝试记录、事件和资源分配记录。
- [ ] P0 用 Redis 实现可确认、可重试、可恢复的任务队列。
- [ ] P0 实现一个本地 Executor，先不依赖 K8S 跑通提交到完成。
- [ ] P0 增加 API → DB → Outbox → Queue → Scheduler → Executor → 状态回写的集成测试。

## 阶段一：基础与单机 Worker Pool

- [ ] P0 创建 `cmd/api`、`cmd/scheduler`、`cmd/publisher`、`cmd/controller` 启动入口。
- [ ] P0 定义 `Executor`、`Worker`、`TaskRepository`、`Queue` 接口。
- [ ] P0 实现视频、图像、Agent 三类模拟 Worker。
- [ ] P0 支持并发上限、任务取消、超时和优雅停机。
- [ ] P1 增加 Worker 心跳、执行耗时和失败原因。

## 阶段二：PostgreSQL、Redis 与可靠投递

- [ ] P0 设计并执行初始迁移：tasks、task_attempts、outbox_events、workflow_nodes。
- [ ] P0 在同一事务内写入任务和 Outbox 事件。
- [ ] P0 实现 Publisher 的批量投递、锁定、重试和死信处理。
- [ ] P0 实现任务状态机和乐观并发控制。
- [ ] P1 增加任务幂等键和重复提交保护。
- [ ] P1 演练数据库提交成功但消息投递失败的恢复场景。

## 阶段三：K8S 动态任务执行

- [ ] P0 使用 `client-go` 创建带任务标签的 Job。
- [ ] P0 实现 Job/Pod 状态映射到任务状态。
- [ ] P0 实现 Watch，并记录断线重连和 ResourceVersion 处理。
- [ ] P0 实现 Informer、Workqueue、事件去重和限速重试。
- [ ] P0 设置 requests、limits、backoffLimit、activeDeadlineSeconds 和 TTL。
- [ ] P0 任务结束后回收 Job、Pod 和临时资源。
- [ ] P1 增加 CPU/GPU 资源选择、Namespace 配额和优先级。

## 阶段四：Agent Sandbox

- [ ] P0 定义 Sandbox 生命周期：Creating、Ready、Running、Stopping、Expired、Deleted。
- [ ] P0 为 Agent 任务创建独立 Namespace/Pod 或等价隔离环境。
- [ ] P0 接入实时日志流、断点续传和日志大小限制。
- [ ] P0 实现取消、超时、租约续期和孤儿资源清理。
- [ ] P1 增加工作区、代码仓库、Secret 和临时文件挂载策略。
- [ ] P1 增加网络、SecurityContext、只读文件系统等安全策略。

## 阶段五：DAG 工作流与资源调度

- [ ] P0 定义 DAG 节点、边、输入输出和失败策略。
- [ ] P0 校验环、孤立节点、重复节点和不可满足依赖。
- [ ] P0 实现拓扑执行、并行节点和下游触发。
- [ ] P0 实现优先级、租户并发和资源配额。
- [ ] P1 支持节点级重试、跳过、补偿和从断点恢复。
- [ ] P1 记录每个节点的资源使用和执行成本。

## 阶段六：CRD、Controller 与生产化

- [ ] P1 定义 `AITask` 或 `AIWorkflow` CRD。
- [ ] P1 实现 Reconcile 的创建、更新、失败恢复和最终清理。
- [ ] P1 对比“业务调度器直接调用 K8S”和“Controller 声明式调谐”的边界。
- [ ] P1 增加 Prometheus 指标、审计日志和基础告警。
- [ ] P1 编写故障演练：进程重启、Redis 重启、API Server 断连、Pod 被删除。
- [ ] P2 补充 RBAC、租户隔离、限流、审计保留和成本报表。

## 文档与面试沉淀

- [ ] P0 在 `docs/architecture.md` 记录关键架构决策和取舍。
- [ ] P0 每完成一个阶段，更新对应 `docs/todo/*.md` 的验收记录。
- [ ] P1 为 Day 4、5、6、8、9 各写一篇“机制 + 代码 + 故障处理”笔记。
- [ ] P1 为每个重要设计整理背景、方案、替代方案和结果。
- [ ] P1 建立演示脚本，能够从零创建测试任务并清理环境。
