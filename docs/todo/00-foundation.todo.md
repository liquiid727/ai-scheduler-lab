# 00 基础骨架 TODO

目标：建立可以启动、测试和扩展的 Go 工程基础。

- [ ] 初始化 `go.mod`，固定 Go 版本和核心依赖。
- [ ] 建立统一配置：HTTP、PostgreSQL、Redis、Kubernetes、日志和运行环境。
- [ ] 为 `cmd/api`、`cmd/scheduler`、`cmd/publisher`、`cmd/controller` 增加启动入口。
- [ ] 定义统一错误码、请求 ID、结构化日志和优雅停机。
- [ ] 定义健康检查、就绪检查和依赖检查。
- [ ] 建立单元测试、集成测试、竞态检测和 lint 脚本。
- [ ] 记录本地 PostgreSQL、Redis 和 K8S（kind 或 minikube）启动方式。

验收：四个进程可以独立启动；测试和 lint 命令有明确输出；依赖不可用时日志能指出具体原因。
