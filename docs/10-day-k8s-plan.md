# K8S 十日业务实践计划

每天都按“业务场景 → 底层机制 → Go 代码 → 故障测试 → 面试表达”完成，代码统一落到项目目录中。

| 天数 | 学习与实践 | 代码产出 | 验收问题 |
| --- | --- | --- | --- |
| Day 1 | 架构与核心组件 | `deploy/k8s/namespace.yaml`、组件职责图 | 一个 Job 从提交到运行经过哪些组件？ |
| Day 2 | Pod、Deployment、Service | API、Scheduler、Worker 的 Deployment | 为什么任务执行使用 Job 而不是 Deployment？ |
| Day 3 | Job、CronJob | Job 模板、完成/失败清理策略 | `backoffLimit` 和业务重试如何分工？ |
| **Day 4** | **client-go 与 API Server** | **动态创建 Job、幂等标签、RBAC** | **创建请求超时后如何判断 Job 是否已创建？** |
| **Day 5** | **Watch、Informer** | **Informer + Workqueue + 状态映射** | **事件重复、乱序、断线时如何保证一致性？** |
| **Day 6** | **资源调度与限制** | **requests/limits、ResourceQuota、优先级** | **CPU/GPU 不足时任务如何排队和恢复？** |
| Day 7 | Redis、KEDA、弹性 Worker | 队列长度指标和扩缩容清单 | 扩缩容期间如何避免任务重复消费？ |
| **Day 8** | **Sandbox 生命周期与隔离** | **Agent Pod、日志、取消、清理控制器** | **如何防止租户越权和孤儿资源？** |
| **Day 9** | **CRD、Controller、Reconcile** | **AITask CRD、Controller、状态条件** | **Reconcile 为什么必须幂等？** |
| Day 10 | DAG 与完整调度 | AIWorkflow CRD/服务、演示脚本 | 一个节点失败时下游和资源如何处理？ |
