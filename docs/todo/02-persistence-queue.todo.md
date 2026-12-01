# 02 PostgreSQL、Redis 与可靠队列 TODO

目标：把任务状态和执行记录持久化，并建立可恢复的消息投递链路。

- [ ] 创建 tasks、task_attempts、outbox_events、task_logs、resource_allocations 表。
- [ ] 为状态、租户、优先级、创建时间和幂等键建立索引。
- [ ] 实现 Repository 的事务接口和乐观并发更新。
- [ ] API 创建任务时在同一事务中写入任务和 Outbox 事件。
- [ ] Publisher 实现批量拉取、锁定、投递、确认、重试和死信。
- [ ] Queue 消息携带 task ID、attempt、schema version 和 trace ID。
- [ ] 模拟 DB 成功/Redis 失败、重复投递、消费者崩溃和恢复。

验收：重启 Publisher 或 Scheduler 后任务仍能继续；重复消息不重复执行；所有状态变化可从数据库审计。
