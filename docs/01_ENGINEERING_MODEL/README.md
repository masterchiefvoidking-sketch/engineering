# Engineering Model

The engineering model defines the core concepts, domains, and relationships that govern software creation in this ecosystem.

## Core Definition

**Engineering** is the practice of transforming intent into reliable, maintainable software through structured workflows across defined domains.

## The Fifteen Domains

Engineering organizes around fifteen domains. Each domain has a conceptual model defined in this repository. Implementations will live in future repositories.

| # | Domain | Model Document |
|---|--------|----------------|
| 1 | Repositories | [03_REPOSITORY_MODEL](../03_REPOSITORY_MODEL/README.md) |
| 2 | Packages | [09_PACKAGE_MODEL](../09_PACKAGE_MODEL/README.md) |
| 3 | Source | [DOMAINS.md](DOMAINS.md#source) |
| 4 | Builds | [04_BUILD_MODEL](../04_BUILD_MODEL/README.md) |
| 5 | Tests | [05_TEST_MODEL](../05_TEST_MODEL/README.md) |
| 6 | Releases | [06_RELEASE_MODEL](../06_RELEASE_MODEL/README.md) |
| 7 | Documentation | [11_DOCUMENTATION](../11_DOCUMENTATION/README.md) |
| 8 | Dependencies | [DOMAINS.md](DOMAINS.md#dependencies) |
| 9 | Reviews | [07_REVIEW_MODEL](../07_REVIEW_MODEL/README.md) |
| 10 | Quality | [DOMAINS.md](DOMAINS.md#quality) |
| 11 | Debugging | [08_DEBUG_MODEL](../08_DEBUG_MODEL/README.md) |
| 12 | Profiling | [DOMAINS.md](DOMAINS.md#profiling) |
| 13 | Toolchains | [DOMAINS.md](DOMAINS.md#toolchains) |
| 14 | Generators | [13_FUTURE/generators.md](../13_FUTURE/generators.md) |
| 15 | Environments | [10_ENVIRONMENTS](../10_ENVIRONMENTS/README.md) |

See [DOMAINS.md](DOMAINS.md) for full domain definitions.

## Conceptual Layers

```
┌──────────────────────────────────────────────┐
│              INTENT & PLANNING                │
│  requirements · design · roadmap              │
└────────────────────┬─────────────────────────┘
                     ▼
┌──────────────────────────────────────────────┐
│              AUTHORING & STORAGE              │
│  source · repositories · documentation        │
└────────────────────┬─────────────────────────┘
                     ▼
┌──────────────────────────────────────────────┐
│           TRANSFORMATION & VERIFICATION     │
│  builds · tests · dependencies · toolchains   │
└────────────────────┬─────────────────────────┘
                     ▼
┌──────────────────────────────────────────────┐
│            INSPECTION & QUALITY               │
│  reviews · quality · debugging · profiling  │
└────────────────────┬─────────────────────────┘
                     ▼
┌──────────────────────────────────────────────┐
│              PACKAGING & DELIVERY             │
│  packages · releases · environments           │
└──────────────────────────────────────────────┘
```

## Workflows

Engineering workflows describe how work moves between domains. See [WORKFLOWS.md](WORKFLOWS.md).

Primary workflows:

1. **Develop** — author source, commit to repository, run local builds and tests
2. **Review** — submit changes for inspection, address feedback, gain approval
3. **Integrate** — merge approved changes into integration branches
4. **Verify** — run full test suites and quality gates
5. **Release** — package, version, and publish deliverables
6. **Maintain** — debug defects, profile performance, evolve documentation

## Relationships to Foundations

Engineering does not exist in isolation. Every workflow invokes foundation services:

- **identity** — who performed each action
- **events** — what happened and when
- **storage** — where artifacts persist
- **orchestrator** — how multi-step processes coordinate
- **qualification** — whether artifacts pass gates

## Implementation Status

| Layer | Status |
|-------|--------|
| Conceptual model | Defined in this repository |
| Vocabulary | Defined in this repository |
| Workflows | Described, not executable |
| Tool implementations | Planned in future repositories |
