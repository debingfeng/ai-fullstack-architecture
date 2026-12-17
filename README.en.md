# AI Fullstack Architecture

> A Practical Guide to Full-Stack Architecture in the AI Era

[简体中文](./README.md) | **English**

A structured learning and practice roadmap for frontend engineers aspiring to become full-stack engineers or software architects.

Through AI-assisted development and real-world SaaS scenarios, this project covers database architecture, backend services, frontend engineering, system design, DevOps, and AI agent engineering, with the goal of independently designing, building, deploying, and evolving SaaS products.

**Chickadee Stationery · AI Retail Lab** follows two fictional stationery shops as they use sales data to choose products to feature, draft copy with AI, and verify the claims. This repository contains guides and examples. Use a separate project for exercises. Start with the [overview (Chinese)](./docs/00-overview.md) and track your progress on the [26-week roadmap (Chinese)](./ROADMAP.md).

## Skills and learning roadmap

Allow 2–3 hours for setup, then spend 4–6 hours a week working from SQL fundamentals to product delivery. Use an AI agent from week one to review designs, plan tests, and reflect on results.

| Weeks | Guide | What you'll demonstrate |
| --- | --- | --- |
| W01–08 | [Database and data architecture (Chinese)](./docs/01-database.md) | A multi-tenant schema, transaction and performance tests, and a first deployment |
| W09–12 | [Backend services (Chinese)](./docs/02-backend.md) | Modular APIs with authorization and idempotency tests |
| W13–15 | [Frontend and full-stack architecture (Chinese)](./docs/03-frontend.md) | A copy review workflow that recovers from network failures, with end-to-end tests |
| W16–18 | [System design and distributed systems (Chinese)](./docs/04-system-design.md) | Capacity estimates, reliable jobs, and architecture decision records |
| W19–21 | [DevOps and observability (Chinese)](./docs/05-devops.md) | Automated releases, alerts, and recovery drills |
| W22–23 | [AI agent engineering (Chinese)](./docs/06-ai-agent.md) | Evaluations of retail answers, agent regression tests, and productivity measurements |
| W24–26 | [Shopify integration and capstone (Chinese)](./docs/07-shopify-saas.md) | An MVP demo, platform integration results, and product hypotheses |

## Study routine and check-ins

Plan each study week in one GitHub issue or a local journal entry. After each session, record the result, evidence, and next step. Check off a week on the roadmap only after you’ve reviewed the evidence and confirmed that you meet the criteria. Every four weeks, revisit a problem with one assumption changed. At the end of each module, prepare one piece of work to share. See the [check-in guide (Chinese)](./CHECKIN.md) for templates and tips on resuming after a break.

## Tech stack

- **Frontend** · React, TypeScript, and Vite. Choose Next.js when rendering requirements justify it. Test critical workflows with Playwright.
- **Backend and data** · NestJS with Fastify. Start with PostgreSQL 17 and parameterized SQL before introducing Prisma. Go is optional.
- **Delivery and monitoring** · Linux, Docker Compose, CI/CD, Sentry, and OpenTelemetry.

## Repository structure and environment setup

- `docs/` contains the overview, seven guides, and a [shop isolation exercise (Chinese)](./docs/workspace-isolation.md).
- `docs/environment/` covers [local development (Chinese)](./docs/environment/local.md) and [cloud deployment (Chinese)](./docs/environment/cloud.md). In phase 0, verify database persistence using macOS, Docker, and Navicat. Test your first cloud deployment in week 8.

## Practice project

Which notebook should the shop feature for back-to-school season? Weekly sales of red notebooks at Shop A rose from 10 to 15 units. A merchant can ask the assistant how much sales grew, check the figures, and review the draft. The data supports “up 50%.” Calling it the shop’s best seller would require a ranking.

Start with synthetic orders and simulated events. From week 24, use an authorized Shopify development store to practice read-only product sync and webhook processing. Review decisions stay in the lab.

```mermaid
flowchart LR
    UI[Merchant dashboard] --> API[Authentication and shop authorization]
    Event[Shopify events] --> Check[Validation and deduplication]
    API --> Service[Catalog and sales analytics]
    Check --> Service
    Service --> DB[(Products and sales)]
    Service --> AI[AI answers and draft copy]
    AI --> Review[Merchant verification and review]
```

## Contributing

Open an issue or pull request to suggest an edge case or correct a guide. Include the week, reproduction steps, and verification results. Remove sensitive information. For README changes, follow the [collaboration guidelines (Chinese)](./AGENTS.md), update both languages, and check links and diagrams.
