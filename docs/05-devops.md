# 05｜DevOps 与可观测性（第 19～21 周）

[总纲](./00-overview.md) · [04 系统设计与分布式架构](./04-system-design.md) · [06 AI Agent工程化实践](./06-ai-agent.md)

**目标：** 能够独立部署服务、发现故障、定位原因并恢复服务。

## 第 19 周｜Linux、容器与部署工程

- 学习：Linux 用户权限、进程、文件系统、端口、网络、DNS、TLS、Dockerfile、镜像层、容器网络和数据卷。
- 实践：基于第 8 周验证环境，完善 Admin/API 多阶段镜像、非 root 用户、健康检查、网关 HTTPS 和云端私网配置。
- 验收：镜像可在 Linux 云主机部署，服务重启后持久化数据保留，数据库无公网端口，镜像与配置中无秘密。

## 第 20 周｜CI/CD、测试与发布治理

- 学习：持续集成、镜像标签/摘要、环境隔离、Migration 风险、兼容性变更、备份恢复、灰度发布思想、回滚边界。
- 实践：建立 lint、类型检查、单测、集成测试、构建及镜像推送 Pipeline。通过授权的发布流程部署测试环境。
- 验收：能从干净环境重建应用。失败的测试或迁移阻止发布。验证上一版本应用恢复路径，数据库变更单独评估，不盲目回滚 DDL。
- 成本控制：不默认启用付费超额、自动充值或无边界日志存储。配置合理采样与保留周期。

## 第 21 周｜可观测性、容量与恢复

- 学习：日志、指标、Trace、SLO、告警、错误预算、数据库慢查询、应用健康检查。
- 实践：建立 API P95 延迟、5xx 比例、请求量、任务失败率和数据库连接/慢查询监控。前端关注 Web Vitals、JS 错误与路由级性能。
- 结合 Sentry 或 OpenTelemetry 等工具进行验证，避免重复上报及敏感字段泄露。设置测试环境报警并做故障演练。
- 验收：可以通过 traceId 关联请求、错误和日志。设置合理阈值。完成一次备份到独立环境的恢复验证并记录实测恢复时长。

**专项产出：** Dockerfile、云端 Compose、CI/CD 配置、监控面板设计、发布检查单、数据恢复手册。

## 实验｜发布失败与备份恢复

在隔离的 Linux 测试环境中演练。首次部署前准备网关、镜像仓库、独立数据库和密钥。第 8 周的单机 Compose 方案可作为起点。

| 发布阶段 | 检查内容 | 失败处理 |
|---|---|---|
| 构建 | 锁文件、单测、镜像架构和提交号 | 停止推送 |
| 迁移 | 测试库演练、旧应用兼容性和恢复点 | 停止应用更新，核对迁移状态 |
| 启动 | 存活检查、依赖就绪检查和日志 | 保留可用版本，排查启动失败 |
| 验收 | D-7 审核、重复提交、B 店隔离 | 停止扩大流量，按兼容性回退 |

### 本地恢复演练

沿用[本地指南](./environment/local.md)中独立练习项目的 db 容器。先用 R1 通过 D-7，记录两店销量及审核历史。以下命令创建独立恢复库，仅在自己的练习目录逐步执行，任一步报错就先排查。

```bash
mkdir -p backups
stamp=$(date +%Y%m%d%H%M%S)
docker compose exec -T db pg_dump -U lab_admin -Fc saas_lab > "backups/$stamp.dump"
docker compose exec -T db createdb -U lab_admin "restore_$stamp"
docker compose exec -T db pg_restore --exit-on-error -U lab_admin -d "restore_$stamp" < "backups/$stamp.dump"
docker compose exec -T db psql -U lab_admin -d "restore_$stamp" -c 'SELECT current_database();'
```

用 Navicat 连接新库，核对 A 店销量 15 本、B 店 20 本、D-7 已通过且 R1 只对应一条审核记录。记录备份时间点与恢复耗时。单库逻辑备份没有覆盖全局角色、外部密钥和对象存储。另行记录这些依赖的恢复方式。

**交给专项 06**　把只读健康检查和测试环境验收命令写进运行手册。记录可自动执行和需要人工决策的步骤。

## 复盘与参考

- [ ] 保存本篇实验的输入、预期、实际结果及复现命令。
- [ ] 记录一次技术取舍、失败原因和仍需验证的假设。

相关学习资源见[总纲](./00-overview.md)第七章。

[总纲](./00-overview.md) · [04 系统设计与分布式架构](./04-system-design.md) · [06 AI Agent工程化实践](./06-ai-agent.md)
