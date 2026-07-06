# Future Repository: containers

**Status:** Planned  
**Phase:** 5

## Purpose

Build, store, and run container images as reproducible execution environments.

## Scope

### In Scope

- Container image building from build artifacts
- Image storage and versioning via `registry`
- Container runtime (start, stop, exec)
- Image layering and caching
- Integration with `environments` for configuration

### Out of Scope

- Kubernetes or orchestration platform (may be separate)
- Build of non-container artifacts (see `build`)
- Deployment orchestration (see `deployment`)

## Consumes

| Foundation | Usage |
|------------|-------|
| build | Producing image contents |
| registry | Image catalog |
| storage | Image layer persistence |
| resources | Runtime resource allocation |
| environments | Container configuration |

## Engineering Concepts Used

- [Environments](../../10_ENVIRONMENTS/README.md)
- [Build Model](../../04_BUILD_MODEL/README.md)

## Open Questions

- OCI compliance as baseline?
- Rootless container support?
- Relationship to `deployment` — are containers the primary deploy unit?
