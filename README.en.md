# AI Fullstack Architecture

> A Practical Guide to Full-Stack Architecture in the AI Era

[简体中文](./README.md) | **English**

A structured learning and practice roadmap for frontend engineers aspiring to become full-stack engineers or software architects.

Through AI-assisted development and real-world SaaS scenarios, this project covers database architecture, backend services, frontend engineering, system design, DevOps, and AI agent engineering, with the goal of independently designing, building, deploying, and evolving SaaS products.

## Learning roadmap

Build a team task management SaaS application in stages. The [roadmap (Chinese)](./ROADMAP.md) includes exercises and acceptance criteria for each stage.

| Stage | Focus | What you'll build |
| --- | --- | --- |
| 1. Databases | Relational modeling, constraints, and indexes | A schema for workspaces, members, and tasks |
| 2. Backend services | Authentication, authorization, and API testing | Task endpoints restricted to workspace members |
| 3. Frontend development | Forms, request states, and error handling | A board for creating and filtering tasks |
| 4. System design | Concurrent updates and conflict resolution | Safeguards against silently overwriting edits |
| 5. DevOps | Continuous integration, deployment, and rollback | A repeatable release process |
| 6. AI engineering | Tool permissions and output evaluation | A read-only assistant that summarizes tasks |

## Tech stack

These tools are suggestions for the exercises. The repository doesn't yet include a runnable application.

| Layer | Suggested tools |
| --- | --- |
| Database | PostgreSQL |
| Backend | TypeScript, Node.js, Fastify |
| Frontend | TypeScript, React, Vite |
| Testing and delivery | Vitest, Docker Compose, GitHub Actions |
| AI engineering | A model API that supports tool calling and a fixed set of regression test cases |

## Repository structure

- [README.md](./README.md) and [README.en.md](./README.en.md) introduce the project in Chinese and English.
- [ROADMAP.md (Chinese)](./ROADMAP.md) lists exercises and acceptance criteria for each stage.
- [docs/ (Chinese)](./docs/) contains topic guides and practice notes.
- [AGENTS.md (Chinese)](./AGENTS.md) explains how to maintain both versions of the README.

## Environment setup

You only need a browser to read the guides. To work locally, install Git and run the following commands.

```sh
git clone https://github.com/debingfeng/ai-fullstack-architecture.git
cd ai-fullstack-architecture
git status
```

Open `ROADMAP.md` to start the first stage. If you're following the suggested stack, set up PostgreSQL first, then install Node.js LTS and npm when you start building the backend and frontend. There are currently no project dependencies to install.

## Practice project

Start with [workspace data isolation (Chinese)](./docs/workspace-isolation.md) to design access rules for the team task management app. Create one task in each of two workspaces and verify that members can only view and edit tasks in their own workspace.

The diagram shows the proposed architecture. Users can work with tasks directly or ask the AI assistant for a summary. The backend checks workspace membership in both cases.

```mermaid
flowchart LR
    UI[Task board] -->|View and edit| API[Task service]
    UI -->|Request summary| Agent[Summary assistant]
    Agent -->|Read-only tool| API
    API -->|Read and write by workspace| DB[(Task database)]
```

## Contributing

Open an issue to report a problem or submit a pull request to improve an exercise or guide. Include the learning stage, why the change helps, and how you verified it. For README changes, follow the [bilingual documentation guidelines (Chinese)](./AGENTS.md), update both versions, check relative links, and preview the Mermaid diagrams.
