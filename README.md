# AI Fullstack Architecture

> AI 时代全栈架构能力建设指南

**简体中文** | [English](./README.en.md)

面向希望从前端工程师进阶为全栈工程师或架构师的开发者，以 AI Agent 为研发辅助工具，以真实业务场景为实践载体，系统构建数据库、后端服务、前端应用、系统设计、DevOps 及 AI 工程化能力，逐步实现独立设计、开发、部署和持续迭代 SaaS 产品的目标。

## 学习路线

建议围绕同一个团队任务管理 SaaS 逐步练习。每个阶段的练习和验收标准见[学习路线图](./ROADMAP.md)。

| 阶段 | 学习重点 | 实践成果 |
| --- | --- | --- |
| 1. 数据库 | 关系建模、约束与索引 | 工作区、成员与任务的数据模型 |
| 2. 后端服务 | 身份认证、授权与 API 测试 | 仅允许成员访问的任务接口 |
| 3. 前端应用 | 表单、请求状态与错误处理 | 可创建和筛选任务的看板 |
| 4. 系统设计 | 并发更新与冲突处理 | 防止编辑内容被静默覆盖 |
| 5. DevOps | 持续集成、部署与回滚 | 可重复执行的发布流程 |
| 6. AI 工程化 | 工具权限与输出评估 | 只读的任务摘要助手 |

## 技术栈

以下是练习推荐选型，仓库尚未包含可运行的应用。

| 层次 | 推荐工具 |
| --- | --- |
| 数据库 | PostgreSQL |
| 后端 | TypeScript、Node.js、Fastify |
| 前端 | TypeScript、React、Vite |
| 测试与交付 | Vitest、Docker Compose、GitHub Actions |
| AI 工程化 | 支持工具调用的模型 API、用于回归评估的固定样例 |

## 目录结构

- [README.md](./README.md) 和 [README.en.md](./README.en.md) 提供中英文项目介绍。
- [ROADMAP.md](./ROADMAP.md) 列出各阶段的练习与验收标准。
- [docs/](./docs/) 存放中文专项指南和实践笔记。
- [AGENTS.md](./AGENTS.md) 说明双语文档维护规范。

## 环境搭建

阅读文档只需浏览器。如需本地学习，请安装 Git 并运行以下命令。

```sh
git clone https://github.com/debingfeng/ai-fullstack-architecture.git
cd ai-fullstack-architecture
git status
```

打开 `ROADMAP.md` 开始第一阶段。按推荐技术栈实践时，先准备 PostgreSQL，开发前后端时再安装 Node.js LTS 和 npm。仓库目前无需安装项目依赖。

## 实践项目

建议从[工作区数据隔离](./docs/workspace-isolation.md)开始，为团队任务管理 SaaS 设计访问规则。让两个团队各建一条任务，验证成员只能查看和修改自己所在工作区的任务。

下图展示目标架构。用户可以直接操作任务，也可以请求 AI 助手生成摘要。两条路径都由后端校验成员权限。

```mermaid
flowchart LR
    UI[任务看板] -->|查看与编辑| API[任务服务]
    UI -->|请求摘要| Agent[摘要助手]
    Agent -->|只读工具| API
    API -->|按工作区查询与写入| DB[(任务数据库)]
```

## 贡献指南

欢迎通过 Issue 提出问题，或提交 Pull Request 改进练习与文档。请说明涉及的学习阶段、改动原因和验证方法。修改 README 时，请按[双语维护规范](./AGENTS.md)同步更新两版，检查相对链接并预览 Mermaid 图。
