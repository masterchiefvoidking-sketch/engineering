# Build Model

Conceptual model for transforming source into artifacts.

## Definition

A **build** is a deterministic (or intentionally non-deterministic) transformation of source inputs into output artifacts, governed by build configuration and toolchain versions.

## Core Concepts

### Build

| Attribute | Description |
|-----------|-------------|
| ID | Unique identifier for this build run |
| Inputs | Source files, dependencies, configuration |
| Outputs | Artifacts produced |
| Status | Pending, running, succeeded, failed |
| Duration | Time elapsed |
| Toolchain | Compiler and tool versions used |

### Build Target

A named output within a build.

| Type | Example |
|------|---------|
| Binary | Executable program |
| Library | Static or shared library |
| Bundle | Packaged application |
| Image | Container image (future `containers`) |

### Build Graph

Directed acyclic graph of build targets where edges represent dependencies.

```
source ──▶ compile ──▶ link ──▶ binary
              │
              └──▶ test-objects ──▶ test-binary
```

### Build Cache

Stored results of prior builds keyed by input hash. Enables incremental builds by skipping unchanged targets.

| Concept | Description |
|---------|-------------|
| Cache key | Hash of inputs determining cache validity |
| Cache hit | Inputs match cached entry; skip work |
| Cache miss | Inputs changed; execute build |
| Cache eviction | Remove stale entries when storage is limited |

## Build Types

| Type | Trigger | Scope |
|------|---------|-------|
| Local | Developer | Changed targets only |
| CI | Event (push, PR) | Full or affected targets |
| Release | Manual or tag | Full, optimized, reproducible |

## Build Inputs

| Input | Source |
|-------|--------|
| Source files | Repositories |
| Dependencies | Packages |
| Toolchain | Pinned versions |
| Environment | Variables, paths |
| Configuration | Build scripts, manifests |

## Build Outputs

| Output | Destination |
|--------|-------------|
| Artifacts | `storage` foundation |
| Logs | `storage` foundation |
| Events | `events` foundation (build started, completed, failed) |
| Metrics | Duration, cache hit rate |

## Quality Integration

Builds may invoke quality tools as part of the build graph:

| Tool Type | Domain |
|-----------|--------|
| Linter | Toolchains |
| Type checker | Toolchains |
| Formatter check | Toolchains |

Failures in quality tools may fail the build or produce warnings, depending on configuration.

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| orchestrator | Multi-target build coordination |
| resources | CPU, memory allocation |
| storage | Artifact and cache persistence |
| events | Build lifecycle signaling |
| registry | Toolchain version catalog |

## Future Implementation

All build execution belongs in the `build` future repository. This document defines concepts only.
