# Kubernetes 部署清单

这里存放本地和测试环境使用的 Kubernetes 资源清单，按以下顺序逐步补齐：

1. Namespace、ServiceAccount 和最小 RBAC；
2. PostgreSQL、Redis（开发环境可使用外部实例）；
3. API、Scheduler、Publisher、Controller Deployment；
4. Worker 镜像、Job 模板和资源配额；
5. Sandbox 隔离策略、NetworkPolicy 和清理任务；
6. AITask/AIWorkflow CRD 与 Controller 配置。

清单中的业务资源必须带 `app.kubernetes.io/name`、`app.kubernetes.io/component` 和 `ai-scheduler/task-id` 等可追踪标签。
