# Grok Restaurant Ops

A Yunnan-cuisine restaurant group uses Grok Bot to coordinate daily operations across **51 food-delivery stores**. Its Grok Bot team has **15 specialist agents and one lead dispatcher**. The system has been in daily production use since **October 2026**.

This repository is a documentation-only, sanitized showcase of that production system. It contains architecture documentation, a role directory, and a reusable prompt template. A working deployment requires the separate production software, configuration, and integrations.

## Why we built it

Running delivery stores means checking promotion data, following up on tasks, and handling exceptions throughout the day. We needed a way to give each request an owner, verify what came back, and keep routine service failures from interrupting store teams.

## How it works

- **Agent coordination.** Grok Bot gives staff a lead dispatcher for requests that need specialist work. The team routes each request with its scope and acceptance criteria. A dispatch specialist handles triage, routing, and deliverable review within that team.
- **Operational data.** Cloud collectors gather delivery promotion data throughout the day. Operations dashboards make that data available for review, and a shared task board tracks work and follow-up.
- **Monitoring and recovery.** Automated checks watch collectors, backups, and services. They apply authorized fixes for known failure modes and reserve notifications for items that need human action.

Grok Bot is where the dispatchers and specialists receive work, collaborate, and return results. Collectors and monitoring services run separately. Their data and evidence help agents verify what happened before they report an outcome.

## Explore the showcase

- [Architecture](docs/architecture.md) shows how requests move through the agent team and how monitoring handles exceptions.
- [Agent directory](docs/agents.md) describes the responsibilities and boundaries of all 16 agents.
- [Dispatcher prompt template](templates/dispatcher-triage.md) provides a reusable workflow for triage, handoff, and acceptance review.

The materials in this repository are available under the [MIT License](LICENSE).
