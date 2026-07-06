# Future Repository: packaging

**Status:** Planned  
**Phase:** 3

## Purpose

Resolve, install, and publish packages.

## Scope

### In Scope

- Package manifest parsing
- Dependency resolution
- Lock file generation and consumption
- Package publishing to registry
- Package installation in consumer projects
- Integrity verification (checksums, signatures)

### Out of Scope

- Build execution (see `build`)
- Container images (see `containers`)
- Deployment (see `deployment`)

## Consumes

| Foundation | Usage |
|------------|-------|
| build | Producing package artifacts |
| registry | Package catalog |
| storage | Package blob storage |
| identity | Publisher attribution |
| standards | Naming and versioning conventions |

## Engineering Concepts Used

- [Package Model](../../09_PACKAGE_MODEL/README.md)
- [Dependencies domain](../../01_ENGINEERING_MODEL/DOMAINS.md#dependencies)
- [Release Model](../../06_RELEASE_MODEL/README.md)

## Open Questions

- Support multiple ecosystems (npm, pip, cargo) or unified format?
- Private registry vs. public registry?
- How do monorepo packages relate to single-package repos?
