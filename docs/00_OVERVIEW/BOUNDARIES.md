# Boundaries

Explicit boundaries prevent engineering from absorbing responsibilities that belong elsewhere.

## Engineering Owns

| Responsibility | Description |
|----------------|-------------|
| Concepts | What repositories, builds, tests, and releases *mean* |
| Workflows | How engineering work flows between domains |
| Lifecycle | Phases software passes through |
| Vocabulary | Shared terms across engineering tools |
| Architecture | How engineering domains relate |
| Roadmap | When and why tools will be built |
| Future ecosystem | Planned repository topology |

## Engineering Does Not Own

| Responsibility | Future Owner |
|----------------|--------------|
| Git protocol and operations | `git` repository |
| Repository hosting and management | `repositories` repository |
| Build execution and caching | `build` repository |
| Test execution and reporting | `testing` repository |
| Package resolution and publishing | `packaging` repository |
| Deployment orchestration | `deployment` repository |
| Doc generation and publishing | `documentation` repository |
| Interactive shell and REPL | `terminal` repository |
| Container images and runtime | `containers` repository |
| Environment provisioning | `environments` repository |
| Pull request and code review tooling | `code-review` repository |
| Debugger integration | `debugging` repository |
| Performance profiling tools | `profiling` repository |
| Code and project scaffolding | `generators` repository |

## Foundation Consumption

Engineering consumes foundations; it does not reimplement them.

| Foundation | Engineering Uses It For |
|------------|------------------------|
| constitution | Governing principles for engineering decisions |
| governance | Who can approve releases, merge code, change standards |
| standards | Naming, formatting, and structural conventions |
| contracts | APIs between engineering tools and other domains |
| identity | Who authored, reviewed, or approved changes |
| storage | Where artifacts, logs, and caches live |
| search | Finding code, docs, issues, and releases |
| events | Signaling build completion, test failure, release |
| orchestrator | Coordinating multi-step pipelines |
| resources | CPU, memory, and quota for builds and tests |
| registry | Cataloging packages, images, and tool versions |
| memory | Historical context for decisions and incidents |
| reasoning | Automated analysis of code and test results |
| communication | Notifying stakeholders of review requests and releases |
| qualification | Certifying that artifacts meet quality gates |

## Anti-Patterns

- Embedding git commands in this repository
- Defining CI YAML or build scripts here
- Creating stub implementations "for later"
- Claiming ownership of deployment or container concerns
- Duplicating governance or identity models
