# Package Model

Conceptual model for distributable, versioned software units.

## Definition

A **package** is a named, versioned artifact with metadata, designed to be consumed as a dependency or distributed for installation.

## Core Concepts

### Package

| Attribute | Description |
|-----------|-------------|
| Name | Unique identifier (often scoped) |
| Version | Release version of this package |
| Contents | Files included in the package |
| Metadata | Description, license, authors, dependencies |
| Integrity | Checksum or signature |

### Registry

A catalog of available packages.

| Function | Description |
|----------|-------------|
| Index | List available packages and versions |
| Resolve | Determine compatible versions |
| Publish | Add new package versions |
| Yank | Mark versions as unavailable |

Registry implementation uses the `registry` foundation.

### Resolution

Process of determining a compatible set of package versions.

| Input | Description |
|-------|-------------|
| Manifest | Direct dependency declarations |
| Constraints | Version ranges |
| Lock file | Previously resolved versions |

| Output | Description |
|--------|-------------|
| Resolved graph | Exact versions for all dependencies |
| Conflicts | Incompatible requirements (if any) |

### Lock File

Pinned dependency versions ensuring reproducible installs across environments.

| Property | Description |
|----------|-------------|
| Immutable | Updated only by explicit resolution |
| Committed | Stored in repository alongside source |
| Platform-specific | May vary by OS or architecture |

## Package Types

| Type | Distribution | Consumption |
|------|-------------|-------------|
| Library | Compiled or source | Build-time dependency |
| Application | Executable or bundle | End-user installation |
| Tool | CLI or utility | Developer tooling |
| Meta | Configuration only | Build orchestration |

## Package Lifecycle

```
Build ──▶ Package ──▶ Publish ──▶ Resolve ──▶ Install
```

| Step | Activity | Future Owner |
|------|----------|--------------|
| Build | Produce artifacts | `build` |
| Package | Bundle with metadata | `packaging` |
| Publish | Upload to registry | `packaging` |
| Resolve | Determine versions | `packaging` |
| Install | Place in consumer project | `packaging` |

## Dependency Relationship

Packages declare dependencies on other packages. See Dependencies domain in [DOMAINS.md](../01_ENGINEERING_MODEL/DOMAINS.md#dependencies).

```
package-a@1.0
├── package-b@2.1
│   └── package-d@1.0
└── package-c@3.0
    └── package-d@1.0  (shared, deduplicated)
```

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| registry | Package catalog |
| storage | Package blob persistence |
| identity | Publisher attribution |
| standards | Naming and versioning conventions |

## Future Implementation

All package management belongs in the `packaging` future repository. This document defines concepts only.
