# AI Fullstack Architecture

> A Practical Guide to Full-Stack Architecture in the AI Era

[简体中文](./README.md) | **English**

A structured learning and practice roadmap for frontend engineers aspiring to become full-stack engineers or software architects.

Through AI-assisted development and real-world SaaS scenarios, this project covers database architecture, backend services, frontend engineering, system design, DevOps, and AI agent engineering, with the goal of independently designing, building, deploying, and evolving SaaS products.

The project follows a **Shopify inventory and purchasing SaaS app** from its first database schema to delivery. This repository contains guides and examples. Use a separate project for the exercises. Start with the [overview (Chinese)](./docs/00-overview.md) and track your progress on the [26-week roadmap (Chinese)](./ROADMAP.md).

## Skills and learning roadmap

Allow 2–3 hours for setup, then spend 4–6 hours a week working from SQL fundamentals to product delivery. Use an AI agent from week one to review designs, plan tests, and reflect on results.

| Weeks | Guide | What you'll demonstrate |
| --- | --- | --- |
| W01–08 | [Database and data architecture (Chinese)](./docs/01-database.md) | A multi-tenant schema, transaction and performance tests, and a first deployment |
| W09–12 | [Backend services (Chinese)](./docs/02-backend.md) | Modular APIs with authorization and idempotency tests |
| W13–15 | [Frontend and full-stack architecture (Chinese)](./docs/03-frontend.md) | A receiving workflow that recovers from network failures, with end-to-end tests |
| W16–18 | [System design and distributed systems (Chinese)](./docs/04-system-design.md) | Capacity estimates, reliable jobs, and architecture decision records |
| W19–21 | [DevOps and observability (Chinese)](./docs/05-devops.md) | Automated releases, alerts, and recovery drills |
| W22–23 | [AI agent engineering (Chinese)](./docs/06-ai-agent.md) | Reusable prompts, regression tests, and productivity measurements |
| W24–26 | [Shopify SaaS capstone (Chinese)](./docs/07-shopify-saas.md) | An MVP demo, platform integration results, and product hypotheses |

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

Shop A orders five units. The connection drops just as a staff member records the first three. How can they confirm the receipt without counting the stock twice on retry? Use this order to verify balances, stock movements, and shop isolation. Start with simulated events and test with an authorized development store from week 24 onward.

```mermaid
flowchart LR
    UI[Merchant dashboard] --> API[Authentication and shop authorization]
    Event[Shopify events] --> Check[Validation and deduplication]
    API --> Service[Purchasing and inventory service]
    Check --> Service
    Service --> DB[(Balances and stock movements)]
```

## Contributing

Open an issue or pull request to suggest an edge case or correct a guide. Include the week, reproduction steps, and verification results. Remove sensitive information. For README changes, follow the [collaboration guidelines (Chinese)](./AGENTS.md), update both languages, and check links and diagrams.
