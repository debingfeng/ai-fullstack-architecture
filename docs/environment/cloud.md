# 云端容器化部署（第 8 周初步实践，第 19～21 周深化）

建议初次部署使用一台独立的 Linux 云主机（例如 Ubuntu LTS）+ Docker Engine + Docker Compose，作为练习环境。应用服务和数据库使用不同容器。

```mermaid
flowchart LR
    U["公网浏览器 / Shopify"] --> G["HTTPS 网关"]
    G --> F["前端容器"]
    G --> A["API 容器"]
    A --> D["PostgreSQL：私有网络"]
    D --> V[("持久化数据卷 / 云盘")]
    D --> K["异地备份"]
    CI["CI / 镜像仓库"] --> F
    CI --> A
```

[本地环境](./local.md) · [DevOps 专项](../05-devops.md) · [路线图](../../ROADMAP.md)

以下为后续里程碑，本仓库仅提供文档示例，部署文件需在独立练习项目中准备。

部署步骤如下。

1. 创建 Linux 云主机，配置 SSH 密钥、防火墙及安全组（公网仅开放必要的 HTTPS/HTTP，SSH 限制来源。禁止开放数据库 5432）。
2. 按 [Docker Engine 安装文档](https://docs.docker.com/engine/install/ubuntu/) 安装 Engine，再验证 Compose 插件和服务。
3. 为管理端和 API 分别编写多阶段 Dockerfile，固定运行时版本，使用非 root 用户，排除开发依赖和真实凭据。通过 CI 构建镜像并推送私有镜像仓库。
4. 检查 Mac 与云主机的架构差异。如果云主机为 x86_64，使用 Buildx 构建 linux/amd64 镜像。如果同时支持 ARM 云服务器，可构建 linux/arm64 与 linux/amd64 多架构镜像。
5. 编写独立 `compose.cloud.yaml`：网关仅发布必要的端口。Admin、API 和 DB 使用容器网络通信。DB 不配置 ports。为数据库配置命名卷及持久化云盘。设置健康检查、重启策略和日志轮转。
6. 使用云端密钥管理或权限受限的 secrets 文件注入凭据。应用角色与迁移角色分离，数据库密码不进入镜像、源码或前端构建产物。
7. 按已审查的迁移方案执行独立 migration 任务（用对应 Prisma 版本的发布命令），确认成功后启动/更新应用。用 HTTPS、健康检查及 API 冒烟测试验证部署。
8. 自动备份至独立存储并定期演练恢复。发布前检查迁移兼容性，保留上一版本镜像及明确的回退方案。避免将 Docker 数据卷或云盘快照当成唯一备份。

当云端 compose 文件、镜像及 secrets 已就绪后，可使用如下典型操作进行部署（非完整生产部署脚本）：

```bash
docker compose -f compose.cloud.yaml config --quiet
docker compose -f compose.cloud.yaml pull
# 自建数据库时先启动 db，并确认健康。托管数据库则跳过此步
docker compose -f compose.cloud.yaml up -d --wait db
# 使用项目约定的独立命令执行迁移，确认成功后再启动应用
docker compose -f compose.cloud.yaml up -d
docker compose -f compose.cloud.yaml ps
docker compose -f compose.cloud.yaml logs --tail=100 api
```

**生产选型原则：** 单机 Compose 适合学习和低复杂度验证，不提供数据库高可用。真正对外收费的 SaaS 建议优先评估托管 PostgreSQL、独立备份/PITR、私有网络、监控告警和容量规划。业务服务仍可容器化部署。是否自建数据库应根据运维能力、可用性及成本决定，暂不要求 Kubernetes。


## 验收

- [ ] 第 8 周：至少完成一次云端容器化部署、HTTPS/API 验证及备份恢复演练。

参考资料：[Docker Compose 部署](https://docs.docker.com/compose/how-tos/production/)、[多架构镜像构建](https://docs.docker.com/build/building/multi-platform/)、[Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)。
