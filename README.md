# Orca Agents

Personal collection of Orca agent projects for sharing and reuse.

Each top-level project directory is self-contained. The first project is
`product-lead`, an Orca Bot for product decisions,
architecture decisions, narrow low-cost worker tasks, evidence-based
verification, integration, and recovery.

## Projects

| Project | Purpose |
| --- | --- |
| [`product-lead`](product-lead/) · [中文说明](product-lead/README.md) | Orca Bot profile and operating prompt for a product and architecture controller with tightly scoped engineering dispatches |

## Layout

```text
product-lead/
├── README.md
├── BOT-SETUP.md
├── SOUL.md
├── SKILL.md
├── product.md
├── architecture.md
├── card.md
├── operations.md
├── coupling.md
├── protocol.md
├── recovery.md
└── example.md
```

Prompts are written in English. User-facing explanations can follow the
language of the person using the agent.

## Sharing policy

This repository is intended for personal sharing. Projects should remain
self-contained and should not depend on a specific application repository.
