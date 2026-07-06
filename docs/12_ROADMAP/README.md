# Engineering Roadmap

Planned evolution of the engineering kingdom from conceptual foundation to tool ecosystem.

## Current State

**Phase 0: Foundation** (current)

- Engineering concepts, domains, and vocabulary defined
- Lifecycle and workflow models documented
- Future repositories planned
- No implementations, no runtime, no fake integrations

## Evolution Phases

### Phase 1: Version Control

Establish the ability to track and share source code.

| Deliverable | Repository | Depends On |
|-------------|------------|------------|
| Git operations | `git` | identity, storage |
| Repository hosting | `repositories` | git, identity, governance, storage |

**Unlocks:** Source authoring with history, branching, collaboration

### Phase 2: Build and Test

Establish transformation and verification capabilities.

| Deliverable | Repository | Depends On |
|-------------|------------|------------|
| Build execution | `build` | repositories, resources, orchestrator |
| Test execution | `testing` | build, environments, qualification |

**Unlocks:** Automated verification, quality gates

### Phase 3: Package and Release

Establish distributable artifacts.

| Deliverable | Repository | Depends On |
|-------------|------------|------------|
| Package management | `packaging` | build, registry |
| Release automation | (part of packaging + deployment) | testing, qualification |

**Unlocks:** Dependency management, versioned distribution

### Phase 4: Review and Quality

Establish change inspection workflows.

| Deliverable | Repository | Depends On |
|-------------|------------|------------|
| Code review tooling | `code-review` | repositories, testing, communication |
| Quality enforcement | (integrates testing, build, qualification) | qualification, governance |

**Unlocks:** Governed integration, automated gates

### Phase 5: Environments and Deployment

Establish execution contexts and delivery.

| Deliverable | Repository | Depends On |
|-------------|------------|------------|
| Environment provisioning | `environments` | resources, registry |
| Container runtime | `containers` | environments, storage |
| Deployment orchestration | `deployment` | containers, releases, orchestrator |

**Unlocks:** End-to-end delivery pipeline

### Phase 6: Developer Experience

Establish interactive and generative tooling.

| Deliverable | Repository | Depends On |
|-------------|------------|------------|
| Terminal and shell | `terminal` | environments |
| Debugging tools | `debugging` | environments, repositories |
| Profiling tools | `profiling` | debugging, testing |
| Code generators | `generators` | repositories, standards |
| Doc generation | `documentation` | repositories, build |

**Unlocks:** Full developer workbench (future, separate from this kingdom)

## Dependency Graph

```
                    ┌─────────┐
                    │   git   │
                    └────┬────┘
                         │
                    ┌────▼────────┐
                    │ repositories │
                    └────┬────────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         ┌────▼───┐ ┌───▼────┐ ┌───▼──────┐
         │ build  │ │  code- │ │generators│
         └───┬────┘ │ review │ └──────────┘
             │      └───┬────┘
        ┌────▼────┐     │
        │ testing │◀────┘
        └────┬────┘
             │
        ┌────▼─────┐
        │ packaging│
        └────┬─────┘
             │
    ┌────────┼────────┐
    │        │        │
┌───▼──┐ ┌───▼────┐ ┌─▼──────────┐
│deploy│ │  docs  │ │environments│
└───┬──┘ └────────┘ └─────┬──────┘
    │                     │
    │              ┌──────┼──────┐
    │              │      │      │
    │         ┌────▼─┐ ┌──▼───┐ ┌▼────────┐
    │         │containers│debug│ │profiling│
    │         └────┘ └──┬───┘ └─────────┘
    │                   │
    └───────────────────┼───────────┐
                        │           │
                   ┌────▼────┐      │
                   │terminal │◀─────┘
                   └─────────┘
```

## Principles for Roadmap Execution

1. **One repository at a time** — each tool is focused and complete before the next begins
2. **Concepts first** — update engineering docs when implementation reveals gaps
3. **Foundation consumption** — never reimplement identity, storage, events, etc.
4. **Honest status** — document what works and what does not
5. **No premature workbench** — IDE integration comes after core tools exist

## Next Step

See [13_FUTURE/README.md](../13_FUTURE/README.md) for detailed plans.

**Recommended next repository:** `git` — version control is the foundation for all other engineering tools.
