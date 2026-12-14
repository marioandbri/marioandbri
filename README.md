# Mario Andrés Brito

Senior Full-Stack Engineer based in Santiago, Chile.

I build web and mobile applications and the tools engineers use to ship and maintain them. My background is in IT operations, and I'm particularly interested in how systems recover from failures.

## What I'm building

### AI software factories

I'm leading the design and implementation of two AI software factories built on a shared architecture. One is for engineering teams maintaining software across repositories. The other is for building and operating new products.

Here are two problems I work on.

- **Reviewing agent-generated changes.** Agents prepare and test changes in isolation. I tie approvals to the exact revision a person reviewed, so further edits require a fresh review.
- **Recovering from interruptions.** A worker can finish an action and crash before reporting success. I use durable state and idempotent operations so the workflow can resume without applying the same change twice.

### [mstack](https://github.com/marioandbri/mstack)

My personal engineering toolkit for AI coding agents, shared across Codex, Claude Code, and Pi.

It started as a collection of instructions and evolved into a system for managing how agents work across projects.

- Versioned instructions and reusable engineering skills.
- Reproducible installations with drift detection and rollback.
- Persistent observations with SQLite, full-text search, and vector retrieval.
- A review process for turning recurring mistakes into improvements.
- Controlled experiments to evaluate changes in agent behavior.

[Architecture & installation](https://github.com/marioandbri/mstack/blob/main/install/README.md) · [Agent maintenance](https://github.com/marioandbri/mstack/pull/3) · [DeepSWE evaluations](https://github.com/marioandbri/mstack/tree/main/evals/deepswe)

## Engineering interests

- **AI engineering** · Coding agents, context engineering, evaluation, and tool integration.
- **Software architecture** · Domain modeling, API design, distributed systems, and data consistency.
- **Developer experience** · Internal tooling, CI/CD, observability, and engineering automation.

## Technologies I work with

| Area | Technologies |
|---|---|
| Languages | TypeScript, Python, PHP, Dart |
| Frontend | React, Next.js, Vue, Nuxt |
| Backend | Node.js, NestJS, Hono, Laravel |
| Mobile | React Native, Expo, Flutter |
| Data | PostgreSQL, SQLite, MySQL, MongoDB |
| Infrastructure | Docker, GitHub Actions, Azure, Cloudflare |

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/marioandresbp/) · Santiago, Chile · English & Spanish
