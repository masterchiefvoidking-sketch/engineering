# Overview

Engineering is the kingdom responsible for software creation within the personal digital ecosystem.

## Purpose

This kingdom defines **what software engineering means** in this ecosystem: the concepts, workflows, lifecycle, vocabulary, and architecture that govern how software is built, tested, reviewed, released, and maintained.

It is a foundation layer. Tools will be built on top of it in separate repositories.

## Position in the Ecosystem

```
┌─────────────────────────────────────────────────────────┐
│                    ECOSYSTEM FOUNDATIONS                 │
│  constitution · governance · standards · contracts       │
│  identity · storage · search · events · orchestrator     │
│  resources · registry · memory · reasoning                 │
│  communication · qualification                           │
└──────────────────────────┬──────────────────────────────┘
                           │ consumes
                           ▼
┌─────────────────────────────────────────────────────────┐
│                      ENGINEERING                         │
│  concepts · workflows · lifecycle · vocabulary           │
│  architecture · roadmap · future ecosystem               │
└──────────────────────────┬──────────────────────────────┘
                           │ will spawn
                           ▼
┌─────────────────────────────────────────────────────────┐
│               FUTURE ENGINEERING TOOLS                   │
│  git · build · testing · packaging · deployment          │
│  terminal · containers · code-review · debugging         │
│  profiling · generators · environments                   │
└─────────────────────────────────────────────────────────┘
```

## Scope Boundaries

### In Scope

- Defining engineering concepts and vocabulary
- Describing workflows and lifecycle phases
- Modeling repositories, builds, tests, releases, and reviews
- Planning the future engineering tool ecosystem
- Establishing architectural relationships between domains

### Out of Scope

- Implementing version control, build systems, or test runners
- Providing IDE or workbench functionality
- Running containers, deployments, or CI pipelines
- Shipping executable tools or libraries

## Key Documents

| Document | Description |
|----------|-------------|
| [Engineering Model](../01_ENGINEERING_MODEL/README.md) | Core concepts and domain definitions |
| [Software Lifecycle](../02_SOFTWARE_LIFECYCLE/README.md) | Phases from conception to retirement |
| [Roadmap](../12_ROADMAP/README.md) | Planned evolution |
| [Future Repositories](../13_FUTURE/README.md) | Planned tool repositories |
| [Baseline Result](../repair/BASELINE_RESULT.md) | What exists today and known gaps |

## Design Philosophy

1. **Honesty** — document what exists and what does not; no pretend integrations.
2. **Separation** — each tool domain will become its own repository.
3. **Consumption** — rely on ecosystem foundations for cross-cutting concerns.
4. **Readiness** — structure documentation so implementations can attach cleanly later.
