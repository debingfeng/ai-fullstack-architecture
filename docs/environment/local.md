# 第 0 阶段 · macOS 本地开发

[路线图](../../ROADMAP.md) · [数据库专项](../01-database.md) · [云端部署](./cloud.md)

建议额外投入 2～3 小时完成本地环境。云端部分先了解架构和部署流程，第 8 周完成首次云端验证，后续第 19～21 周系统化完善。目标是建立能够持续复用的全栈开发环境，而非一开始就搭建复杂的生产集群。

## 1. 环境选型

| 工具 | 本地 macOS 开发 | 云端 Linux 部署 |
|---|---|---|
| 版本管理 | Git、GitHub / GitLab | Git + CI/CD |
| JavaScript 运行时 | Node.js LTS（fnm 管理） | 与项目一致的 Node.js 镜像 |
| 包管理 | pnpm + lockfile | 构建阶段使用锁定依赖 |
| 容器运行时 | Docker Desktop（可选 OrbStack） | Docker Engine + Compose 插件 |
| 数据库 | PostgreSQL 容器，连接本机回环端口 | PostgreSQL 私有容器网络或托管 PostgreSQL |
| 数据库工具 | Navicat（推荐）/ DBeaver / TablePlus、psql | psql、受控运维通道 |
| 开发工具 | VS Code / Cursor / Codex | CI 构建镜像、容器日志及监控 |
| 网关 | 本地开发服务器 | Caddy / Nginx + HTTPS，或云负载均衡 |

建议 Node.js、pnpm、PostgreSQL 主版本在仓库中明确记录，本地和云端保持一致。使用支持维护的版本，按项目兼容性选择，不追求盲目升级。

## 2. macOS 开发环境准备

1. 在终端执行 `uname -m`，确认 Apple Silicon（arm64）或 Intel（x86_64）。
2. 安装 [Homebrew](https://brew.sh/)，按官网安装后的提示将 brew 加入 shell PATH。
3. 安装 Git、fnm、pnpm，并使用 fnm 安装 Node.js LTS（若已有可用版本则跳过）。

```bash
brew install git fnm pnpm
# macOS 默认 zsh。将以下初始化命令添加到 ~/.zshrc
eval "$(fnm env --use-on-cd --shell zsh)"
fnm install --lts --use
node --version
pnpm --version
git --version
```

将实际选择的 Node.js 版本记录到 `.node-version`，在 package.json 的 packageManager 中锁定 pnpm 版本并提交 pnpm-lock.yaml。安装命令不要求重装已有工具。

4. 按官方 [Docker Desktop for Mac 安装指南](https://docs.docker.com/desktop/setup/install/mac-install/) 选择对应芯片版本并启动 Docker。企业使用时留意授权要求。
5. 验证 Docker 服务和 Compose：

```bash
docker version
docker compose version
docker run --rm hello-world
```

6. 可选安装 DBeaver Community：`brew install --cask dbeaver-community`。也可以使用 Navicat、TablePlus 或直接使用容器内 psql，无需另行安装本地 PostgreSQL 服务。

## 3. 创建本地 PostgreSQL 实验环境

以下文件仅为独立练习项目的示例。本指南仓库只提供文档。示例以 PostgreSQL 17 为基线，使用命名卷和本机回环地址。


**compose.yaml**

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: lab_admin
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set local database password}
      POSTGRES_DB: saas_lab
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U lab_admin -d saas_lab"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

**.env.example**（只提交模板，不提交真实密码）

```dotenv
POSTGRES_PASSWORD=replace_with_local_password
```

**.gitignore**（追加到已有规则）

```gitignore
.env
.env.*
!.env.example
backups/
secrets/
```

在独立练习目录中将模板复制为 `.env`，把占位值替换为本机随机密码。确认已有文件不会被覆盖，再验证配置并启动数据库。

```bash
docker compose config --quiet
docker compose up -d --wait db
docker compose ps
docker compose logs --tail=50 db
docker compose exec db psql -U lab_admin -d saas_lab -c "SELECT version(), current_database();"
```

使用 Navicat 新建 PostgreSQL 连接（无需在 macOS 安装 PostgreSQL Server），或通过其他 GUI 连接：Host = 127.0.0.1，Port = 5432，Database = saas_lab，User = lab_admin，Password = .env 中的本地密码。如果端口冲突，将端口映射改为 `127.0.0.1:5433:5432`，重新执行启动命令并同步修改客户端端口，不改变容器端口。

在 Navicat 查询窗口中，或用 `docker compose exec db psql -U lab_admin -d saas_lab` 进入 psql，执行最小 SQL 实验：

```sql
CREATE TABLE IF NOT EXISTS environment_check (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  created_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO environment_check DEFAULT VALUES;
SELECT * FROM environment_check;
```

使用 `docker compose restart db` 重启并查询，验证数据持久化。开发结束可用 `docker compose stop` 停止服务。`docker compose down` 默认保留命名卷。不要执行带 `-v` 的 down 或清理卷命令，除非确认数据可以删除。

说明：lab_admin 是镜像初始化的管理角色，仅用于隔离学习环境。进入 API 开发阶段应创建权限受限的应用角色及独立迁移角色。初始化环境变量只用于首次建立空数据目录，不会自动变更已有数据库的密码。PostgreSQL 18+ 官方镜像的数据目录与本示例不同，升级需按对应版本的指南进行迁移，而不是只换镜像标签。[官方镜像说明](https://hub.docker.com/_/postgres)。

## 4. 本地应用开发模式

本地优先采用“应用进程在 macOS，基础设施运行在容器”的开发方式，保留 React / NestJS 热更新与调试能力。

```mermaid
flowchart LR
    B["浏览器"] --> F["macOS：React / Next.js"]
    F --> A["macOS：NestJS API"]
    A -->|"127.0.0.1:5432"| D["Docker：PostgreSQL"]
    D --> V[("本地命名卷 pgdata")]
```

- 前端通过 API 访问业务数据，不直接连接 PostgreSQL。
- API 通过 `DATABASE_URL` 注入连接信息。在本地使用 127.0.0.1，在容器网络内使用数据库服务名 db。
- 后续 Prisma 或 node-postgres 使用的 URL 格式：`postgresql://APP_USER:ENCODED_PASSWORD@127.0.0.1:5432/saas_lab`（替换占位符，密码中的 URI 特殊字符需编码。应用角色在第 6 周建立）。
- 开发、测试、云端分别使用独立数据库及凭据。测试不得连接生产数据。只将 .env.example 加入 Git。
- 当前阶段无需全部完成 NestJS 和 Prisma 初始化。第 6 周再按选定的 ORM 主版本接入。


## 5. 环境搭建验收清单

- [ ] Mac 上 Node.js、pnpm、Git、Docker、Compose 可用。
- [ ] 本地 PostgreSQL 正常运行，psql / GUI 能连接，完成建表、插入与查询。
- [ ] 重启容器后数据仍存在。理解卷、容器与数据库实例的区别。
- [ ] 独立练习仓库包含环境示例、Compose 文件与 README，无真实凭据。
- [ ] 理解本机、容器及云端的连接地址、CPU 架构和权限差异。

通过后进入[数据库专项](../01-database.md)，从第 1 周的建表和查询练习开始。
