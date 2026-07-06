# Future Repository: build

**Status:** Planned  
**Phase:** 2

## Purpose

Execute builds: transform source into artifacts with caching and incremental support.

## Scope

### In Scope

- Build graph definition and execution
- Incremental builds and caching
- Toolchain invocation (compilers, linters, formatters)
- Build artifact output to `storage`
- Build event emission
- Parallel and distributed build support

### Out of Scope

- Package publishing (see `packaging`)
- Test execution (see `testing`, though build may invoke test targets)
- Deployment (see `deployment`)
- CI server orchestration (uses `orchestrator` foundation)

## Consumes

| Foundation | Usage |
|------------|-------|
| repositories | Source access |
| resources | CPU and memory for builds |
| storage | Cache and artifact persistence |
| orchestrator | Multi-target coordination |
| events | Build lifecycle events |
| registry | Toolchain versions |

## Engineering Concepts Used

- [Build Model](../../04_BUILD_MODEL/README.md)
- [Toolchains domain](../../01_ENGINEERING_MODEL/DOMAINS.md#toolchains)

## Open Questions

- Build definition format (declarative manifest vs. script)?
- Remote cache sharing across machines?
- How do linters integrate — as build targets or separate step?
