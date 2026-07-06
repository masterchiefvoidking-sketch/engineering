# Engineering

The canonical engineering domain for the personal digital ecosystem.

Engineering is responsible for building, maintaining, testing, reviewing, releasing, and evolving software. It consumes ecosystem foundations. It does not replace them.

## What This Repository Is

This repository defines the **engineering kingdom** — the conceptual foundation from which engineering tools will evolve.

- It is **not** an IDE.
- It is **not** a workbench.
- It is **not** a runtime.
- It is **documentation-first** architecture and vocabulary.

## What This Repository Owns

| Domain | Responsibility |
|--------|----------------|
| Engineering concepts | Shared vocabulary and mental models |
| Engineering workflows | How work moves through the domain |
| Engineering lifecycle | From idea to release and beyond |
| Engineering architecture | How engineering subsystems relate |
| Engineering roadmap | Planned evolution of the kingdom |
| Future engineering ecosystem | Planned focused repositories |

## What This Repository Does Not Own

These become future repositories:

- Git implementation
- Build implementation
- Testing framework
- Package manager
- Terminal
- Container runtime
- Deployment
- CI server

## Consumes

Engineering depends on ecosystem foundations but does not duplicate them:

| Foundation | Role for Engineering |
|------------|---------------------|
| constitution | Governing principles |
| governance | Decision authority and process |
| standards | Cross-domain conventions |
| contracts | Inter-domain interfaces |
| identity | Actor and permission models |
| storage | Artifact persistence |
| search | Discovery across artifacts |
| events | Lifecycle signaling |
| orchestrator | Workflow coordination |
| resources | Resource allocation |
| registry | Catalog of known entities |
| memory | Context and history |
| reasoning | Analysis and inference |
| communication | Notifications and messaging |
| qualification | Validation and certification |

## Engineering Domains

Engineering organizes software creation around fifteen domains:

1. [Repositories](docs/03_REPOSITORY_MODEL/README.md) — versioned source containers
2. [Packages](docs/09_PACKAGE_MODEL/README.md) — distributable units
3. [Source](docs/01_ENGINEERING_MODEL/DOMAINS.md#source) — authored code and assets
4. [Builds](docs/04_BUILD_MODEL/README.md) — compilation and assembly
5. [Tests](docs/05_TEST_MODEL/README.md) — verification and validation
6. [Releases](docs/06_RELEASE_MODEL/README.md) — versioned deliverables
7. [Documentation](docs/11_DOCUMENTATION/README.md) — knowledge about software
8. [Dependencies](docs/01_ENGINEERING_MODEL/DOMAINS.md#dependencies) — relationships between artifacts
9. [Reviews](docs/07_REVIEW_MODEL/README.md) — human and automated inspection
10. [Quality](docs/01_ENGINEERING_MODEL/DOMAINS.md#quality) — fitness for purpose
11. [Debugging](docs/08_DEBUG_MODEL/README.md) — defect investigation
12. [Profiling](docs/01_ENGINEERING_MODEL/DOMAINS.md#profiling) — performance analysis
13. [Toolchains](docs/01_ENGINEERING_MODEL/DOMAINS.md#toolchains) — compilers, linters, formatters
14. [Generators](docs/13_FUTURE/generators.md) — scaffolding and code generation
15. [Environments](docs/10_ENVIRONMENTS/README.md) — execution contexts

## Documentation Structure

```
docs/
├── 00_OVERVIEW/           Kingdom orientation
├── 01_ENGINEERING_MODEL/  Core concepts and domains
├── 02_SOFTWARE_LIFECYCLE/ Lifecycle phases
├── 03_REPOSITORY_MODEL/  Repository concepts
├── 04_BUILD_MODEL/        Build concepts
├── 05_TEST_MODEL/         Test concepts
├── 06_RELEASE_MODEL/      Release concepts
├── 07_REVIEW_MODEL/       Review concepts
├── 08_DEBUG_MODEL/        Debug concepts
├── 09_PACKAGE_MODEL/      Package concepts
├── 10_ENVIRONMENTS/       Environment concepts
├── 11_DOCUMENTATION/      Documentation concepts
├── 12_ROADMAP/            Evolution plan
├── 13_FUTURE/             Planned repositories
└── repair/                Baseline and repair records
```

## Getting Started

1. Read [docs/00_OVERVIEW/README.md](docs/00_OVERVIEW/README.md) for kingdom orientation.
2. Read [docs/01_ENGINEERING_MODEL/README.md](docs/01_ENGINEERING_MODEL/README.md) for core concepts.
3. Read [docs/12_ROADMAP/README.md](docs/12_ROADMAP/README.md) for planned evolution.
4. Read [docs/repair/BASELINE_RESULT.md](docs/repair/BASELINE_RESULT.md) for baseline status.

## Principles

- **Documentation first** — concepts before implementations.
- **Small and honest** — no fake integrations or placeholder runtimes.
- **Focused expansion** — each future tool gets its own repository.
- **Foundation consumption** — reuse ecosystem services, don't reimplement them.
