# 数据库迁移

迁移文件按递增编号命名，例如 `000001_create_tasks.up.sql` 和 `000001_create_tasks.down.sql`。

任务状态、Outbox、执行尝试、日志索引和资源分配记录属于核心数据，修改字段前要同步更新 `docs/architecture.md` 和对应 Repository 测试。
