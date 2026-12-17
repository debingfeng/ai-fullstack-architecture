# AI Fullstack Architecture

> AI 时代全栈架构能力建设指南

**简体中文** | [English](./README.en.md)

面向希望从前端工程师进阶为全栈工程师或架构师的开发者，以 AI Agent 为研发辅助工具，以真实业务场景为实践载体，系统构建数据库、后端服务、前端应用、系统设计、DevOps 及 AI 工程化能力，逐步实现独立设计、开发、部署和持续迭代 SaaS 产品的目标。

统一实践项目 **山雀文具社 · AI 零售经营实验室** 以两家虚构文具店为例，探索如何用销售数据选品、用 AI 起草商品文案，并让商家核对依据。仓库提供指南与示例，练习在独立项目中完成。先读[学习总纲](./docs/00-overview.md)，再用[26 周路线图](./ROADMAP.md)跟踪进度。

## 能力体系与学习路线

第 0 阶段预留 2～3 小时。之后每周投入 4～6 小时，从原生 SQL 逐步走到产品交付。AI Agent 从第一周参与方案评审、测试设计和复盘。

| 周次 | 专项指南 | 验收成果 |
| --- | --- | --- |
| W01–08 | [数据库与数据架构](./docs/01-database.md) | 多租户模型、事务与性能实验、首次部署 |
| W09–12 | [后端开发与服务架构](./docs/02-backend.md) | 模块化 API、授权与幂等测试 |
| W13–15 | [前端与全栈应用架构](./docs/03-frontend.md) | 断网后可恢复的文案审核页面与端到端测试 |
| W16–18 | [系统设计与分布式架构](./docs/04-system-design.md) | 容量估算、可靠任务与架构决策记录 |
| W19–21 | [DevOps 与可观测性](./docs/05-devops.md) | 自动发布、告警与恢复演练 |
| W22–23 | [AI Agent 工程化实践](./docs/06-ai-agent.md) | 经营问答评测、Agent 回归测试与效率记录 |
| W24–26 | [Shopify 平台集成与综合实战](./docs/07-shopify-saas.md) | MVP 演示、平台验证记录与产品假设 |

## 持续学习与打卡

每个学习周用一条 GitHub Issue 或一篇本地周记记录计划。每天学完写下结果、证据和下一步。每周验收通过并由本人确认后，才在路线图勾选。每四周用一道变式题复习，每个专项结束时整理一份可展示的成果。模板和中断后的恢复方法见[学习打卡指南](./CHECKIN.md)。

## 技术栈

- **前端** · React、TypeScript、Vite，按渲染需求选择 Next.js。用 Playwright 验证核心流程。
- **后端与数据** · NestJS 搭配 Fastify，先学 PostgreSQL 17 和参数化 SQL，再引入 Prisma。Go 为选修。
- **交付与监控** · Linux、Docker Compose、CI/CD、Sentry 和 OpenTelemetry。

## 目录结构与环境搭建

- `docs/` 收录总纲、七份专项指南和[店铺隔离练习](./docs/workspace-isolation.md)。
- `docs/environment/` 提供[本地开发指南](./docs/environment/local.md)和[云端部署指南](./docs/environment/cloud.md)。第 0 阶段用 macOS、Docker 和 Navicat 验证数据库持久化，第 8 周首次验证云端部署。

## 实践项目

开学季要推荐哪本笔记本？A 店红色笔记本的周销量从 10 本升至 15 本。商家可以追问“增长了多少”，查看原始统计，再决定是否通过 AI 草稿。销量增长 50% 有数据支持，“全店畅销冠军”则需要排名证据。

前期使用合成订单和模拟事件。第 24 周起，在获授权的 Shopify 开发店铺练习只读商品同步与 Webhook 处理。审核结果保存在实验室内。

```mermaid
flowchart LR
    UI[商家管理端] --> API[身份验证与店铺授权]
    Event[Shopify 事件] --> Check[校验与去重]
    API --> Service[商品与销售分析]
    Check --> Service
    Service --> DB[(商品与销售记录)]
    Service --> AI[AI 问答与文案草稿]
    AI --> Review[商家核对与审核]
```

## 贡献指南

欢迎通过 Issue 或 Pull Request 补充反例、修正文档。请注明周次、复现条件和验证结果，移除敏感信息。修改首页时按[协作规范](./AGENTS.md)同步更新中英文版本并检查链接和图示。
