# 03 Kubernetes 执行器与状态监听 TODO

目标：用 client-go 动态创建 Job，并可靠同步 Job/Pod 状态。

- [ ] 创建 Kubernetes client 配置和 RBAC 最小权限清单。
- [ ] 定义 Job 模板：业务标签、资源请求、重试上限、截止时间和 TTL。
- [ ] 以 task ID 作为幂等键，处理“创建请求超时但 Job 已创建”。
- [ ] 实现 Job、Pod 到任务状态的映射。
- [ ] 先实现 Watch，再实现 Informer + Workqueue + 限速重试。
- [ ] 处理 ResourceVersion、断线重连、重复事件和旧事件。
- [ ] 实现 Job/Pod/临时卷的终态回收和清理失败重试。
- [ ] 增加 kind/minikube 集成测试和 API Server 断连测试。

验收：任务执行会创建可追踪的 Job；Job 成功、失败、超时、取消都能正确回写；监听进程重启后不会漏掉终态。
