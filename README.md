# ai-scheduler-lab

面向 AI 任务执行场景的 Go + PostgreSQL + Redis + Kubernetes 调度平台实验项目。

这个项目把 K8S 学习内容放进一个连续的业务系统中：用户提交任务后，平台负责持久化、排队、调度、创建执行环境、同步状态、采集日志、处理重试，并在任务结束后回收资源。最终目标不是堆积独立 Demo，而是沉淀一套可以解释、实现和演进的 AI 计算任务平台。

## 项目目标

项目最终具备四类能力：

1. **AI 计算资源管理**：动态申请 Worker，管理 CPU/GPU 配额、运行状态和资源回收。
2. **分布式任务调度**：支持优先级、并发控制、失败重试、任务恢复和 DAG 依赖。
3. **Agent 执行平台**：为视频、图像和 Agent 任务提供隔离环境、实时日志、取消和结果管理。
4. **异构计算调度**：根据任务类型和资源需求选择合适 Worker，记录资源使用和计算成本。

## 核心业务链路

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant DB as PostgreSQL
    participant O as Outbox Publisher
    participant R as Redis Queue
    participant S as Scheduler
    participant K as Kubernetes
    participant W as Watcher/Informer
    participant X as Worker

    C->>A: 提交任务或工作流
    A->>DB: 保存任务与状态
    A->>DB: 写入 Outbox 事件
    O->>R: 投递可调度任务
    S->>R: 消费并检查优先级/配额
    S->>K: 创建 Job/Sandbox
    K->>X: 启动异构 Worker
    X-->>W: 更新执行状态与日志
    W->>DB: 幂等写回任务状态
    W->>S: 触发下游任务或重试
    S->>K: 回收 Job 与临时资源
```

## 目录结构

```text
ai-scheduler-lab/
├── cmd/
│   ├── api/             # 对外任务管理 API Server
│   ├── scheduler/       # 消费队列并做资源/任务调度
│   ├── publisher/       # Outbox 事件投递到 Redis
│   └── controller/      # 自定义资源的 K8S Controller
├── internal/
│   ├── task/            # 任务模型、状态机、重试策略
│   ├── queue/           # Redis 队列、消息协议、消费确认
│   ├── scheduler/       # 优先级、配额、并发和 Worker 选择
│   ├── executor/        # 本地、容器、K8S 执行器抽象
│   ├── kubernetes/      # client-go、Job、Pod、资源封装
│   ├── watcher/         # Watch/Informer、事件去重和状态同步
│   ├── sandbox/         # Agent 环境生命周期、日志和取消
│   ├── workflow/        # DAG 校验、依赖解析和并行执行
│   └── repository/      # PostgreSQL 持久化与事务
├── workers/
│   ├── video/           # 视频处理 Worker
│   ├── image/           # 图像处理 Worker
│   └── agent/           # Coding/Agent Worker
├── migrations/          # PostgreSQL 数据库迁移
├── deploy/
│   └── k8s/             # Namespace、RBAC、Deployment、Job 等清单
├── scripts/             # 本地开发、迁移、测试和清理脚本
├── docs/
│   ├── todo/            # 分阶段执行清单
│   ├── architecture.md  # 架构与关键设计决策
│   └── 10-day-k8s-plan.md # K8S 十日学习与实践计划
├── TODO.md              # 项目总执行清单
└── README.md
```

## 建设顺序

项目按可运行闭环逐步扩展：

| 阶段 | 交付物 | 关键能力 |
| --- | --- | --- |
| 0. 基础骨架 | Go 模块、配置、日志、迁移 | 可启动、可观测、可测试 |
| 1. 单机 Worker Pool | 视频/图像/Agent 模拟 Worker | Go 并发、取消、超时、资源槽位 |
| 2. 持久化与队列 | PostgreSQL + Redis + Outbox | 状态机、幂等、失败重试、消息投递 |
| 3. K8S 执行器 | Job 创建、状态监听、回收 | client-go、Watch、Informer、资源限制 |
| 4. Sandbox | Agent 独立运行环境 | 日志、取消、隔离、租约和清理 |
| 5. DAG 工作流 | 异构 Worker 编排 | 依赖、并行、优先级、配额 |
| 6. Controller 化 | CRD + Reconcile | 声明式任务、自愈和最终一致性 |
| 7. 生产化 | 故障演练和运行手册 | 恢复、审计、指标、成本和安全 |

每个阶段都要保留可运行的最小闭环，再进入下一阶段。具体任务见 [TODO.md](TODO.md) 和 [docs/todo/](docs/todo/)。

## K8S 十日重点

| 天数 | 学习内容 | 在本项目中的落点 |
| --- | --- | --- |
| Day 1 | 架构与核心组件 | 理解 API Server、Scheduler、Controller、etcd 的职责 |
| Day 2 | Pod、Deployment、Service | 部署 API、Scheduler 和 Worker 服务 |
| Day 3 | Job、CronJob | 执行一次性 AI 异步任务 |
| **Day 4** | **client-go 与 API Server** | **动态创建 Job、设置标签、幂等提交** |
| **Day 5** | **Watch、Informer** | **监听 Job/Pod 状态并同步任务状态** |
| **Day 6** | **Scheduler、资源限制** | **CPU/GPU requests、limits、配额和优先级** |
| Day 7 | Redis、KEDA、弹性 Worker | 从队列长度驱动 Worker 扩缩容 |
| **Day 8** | **Sandbox 生命周期与隔离** | **Agent 环境、日志、取消、超时和回收** |
| **Day 9** | **CRD、Controller、Reconcile** | **声明式 AI 任务资源与自愈** |
| Day 10 | DAG 与完整调度平台 | 多 Agent 工作流编排和故障恢复 |

Day 4、5、6、8、9 是本项目的深入主线；每一天都必须产出代码、测试和一条业务链路，而不是只记录概念笔记。

## 每个章节的学习方法

每个模块的文档和实现都回答以下问题：

- **业务场景**：为什么需要这个能力，任务链路中的输入和输出是什么？
- **底层机制**：K8S、Redis 或 PostgreSQL 在这里承担什么职责？
- **Go 实践**：接口、并发模型、错误处理和测试如何设计？
- **生产设计**：异常、并发、幂等、状态一致性、权限和资源泄漏如何处理？
- **面试沉淀**：如何用问题、方案、权衡和结果讲清楚这段经历？

## 关键设计约束

- 任务状态由明确的状态机驱动，所有状态迁移经过合法性校验。
- PostgreSQL 保存事实数据，Redis 负责可恢复的调度消息；消息不能替代任务持久化。
- API 创建任务和 Outbox 事件必须在同一数据库事务中提交。
- Job、Pod 和消息都使用业务任务 ID 做幂等键，重复事件不能重复执行任务。
- Watch/Informer 事件允许重复和乱序，状态写回必须可重入并检查版本。
- 任务取消、超时、失败和进程重启都必须触发资源回收路径。
- Worker 通过统一 Executor 接口接入，业务逻辑不直接依赖 Kubernetes 客户端。

## 验收标准

完成项目时，至少能演示以下链路：

1. 提交一个视频、图像或 Agent 任务，API 返回任务 ID。
2. 任务进入 PostgreSQL 和 Redis，调度器按优先级和配额选择执行器。
3. K8S 执行器创建带业务标签的 Job，Watcher/Informer 同步 Pending、Running、Succeeded、Failed、Cancelled 等状态。
4. 任务失败按策略重试，重启 Publisher 或 Scheduler 后消息可以恢复，重复事件不会重复执行。
5. Agent 任务能够查看实时日志、主动取消并在超时后自动清理 Pod、Job 和临时目录。
6. DAG 中的并行节点按依赖执行，失败节点按策略中断、跳过或重试下游任务。
7. 指标、结构化日志和审计记录能够解释一次任务从提交到回收的完整过程。

## 本地开发约定

当前仓库先完成文档和目录骨架。实现代码加入后，建议统一提供以下命令：

```bash
make test       # 单元测试与竞态检测
make lint       # 静态检查
make migrate    # 执行数据库迁移
make run-api    # 启动 API Server
make run-all    # 启动本地完整闭环
make clean      # 清理本地任务和测试资源
```

命令的具体实现以 `scripts/` 和后续 Go 模块为准。
