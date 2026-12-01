# 01 任务模型与单机 Worker Pool TODO

目标：先在不依赖 K8S 的情况下，跑通任务提交、并发执行、取消和结果回写。

- [ ] 定义 Task、TaskAttempt、WorkerCapability、ResourceRequest 和 Result 模型。
- [ ] 定义 `Pending/Queued/Running/Succeeded/Failed/Retrying/Cancelled/TimedOut` 状态及迁移表。
- [ ] 定义 `Executor` 接口，隔离本地执行器与未来的 K8S 执行器。
- [ ] 实现 video、image、agent 三种模拟 Worker。
- [ ] 实现 Worker Pool 的并发上限、资源槽位和优雅停机。
- [ ] 支持 context cancel、超时、panic 恢复和错误分类。
- [ ] 增加重复执行、取消竞态、超时和进程退出测试。

验收：一个任务能够在本地完成或失败；取消后不会继续写入成功结果；并发数不会超过配置上限。
