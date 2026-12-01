# 架构与设计决策

本文记录 `ai-scheduler-lab` 的架构边界。实现过程中如果出现新的权衡，先更新本文，再修改代码。

## 组件职责

| 组件 | 主要职责 | 不负责的内容 |
| --- | --- | --- |
| `cmd/api` | 接收任务、查询状态、取消任务、鉴权和参数校验 | 直接创建 K8S Job |
| `cmd/publisher` | 读取 Outbox 并投递 Redis | 决定任务是否有资源可运行 |
| `cmd/scheduler` | 消费队列、选择 Executor、执行配额和并发控制 | 保存任务最终事实 |
| `cmd/controller` | 监听 CRD 并调谐声明式资源 | 取代所有业务状态判断 |
| `internal/repository` | PostgreSQL 事务、查询和状态写回 | 投递 Redis 消息 |
| `internal/queue` | Redis 消息、确认、重试和死信 | 保存任务完整状态 |
| `internal/kubernetes` | 封装 client-go、Job/Pod 和资源操作 | 业务任务编排 |
| `internal/watcher` | Watch/Informer 事件转换和派发 | 直接决定业务重试策略 |
| `internal/executor` | 统一本地、容器和 K8S 执行接口 | 暴露 K8S 细节给上层 |

## 任务状态机

初始状态为 `Pending`。典型路径为：

```text
Pending -> Queued -> Running -> Succeeded
                    ├-------> Failed -> Retrying -> Queued
                    ├-------> Cancelled
                    └-------> TimedOut
```

状态写回必须满足：

- 只允许显式定义的迁移；
- 同一个事件重复到达不会产生副作用；
- 旧版本事件不能覆盖更新版本；
- 终态任务不能被普通事件重新打开；
- 重试次数、下一次执行时间和失败原因可审计。

## 一致性边界

PostgreSQL 是任务状态和执行记录的事实来源。API 在同一事务中写入任务与 Outbox；Publisher 投递成功后记录事件状态。Redis 消息丢失时可以依据 Outbox 和任务状态恢复，Redis 中的消息不能作为唯一事实。

Kubernetes 事件可能重复、乱序或暂时不可见。Watcher 只负责把事件转换为幂等的状态更新请求，真正的状态迁移仍由 `internal/task` 校验。

## 关键故障场景

实现和测试至少覆盖：

- API 写库成功但进程在投递前退出；
- Publisher 投递成功但确认记录前退出；
- Scheduler 消费后崩溃，消息重新可见；
- Job 已创建但创建响应丢失；
- Watch 断线后从 ResourceVersion 继续；
- Pod 被手工删除或节点失联；
- 取消请求与成功事件同时到达；
- 重试达到上限后进入终态；
- 任务终态但 Job 清理失败。
