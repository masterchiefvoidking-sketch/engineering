# Future Repository: environments

**Status:** Planned  
**Phase:** 5

## Purpose

Provision and manage execution environments for build, test, and runtime.

## Scope

### In Scope

- Environment definition (variables, paths, resources)
- Environment creation and teardown
- Environment templates (dev, staging, prod shapes)
- Secret injection via `identity` (not storage of secrets)
- Environment parity validation

### Out of Scope

- Container images (see `containers`)
- Deployment to environments (see `deployment`)
- Cloud infrastructure provisioning (may be separate)

## Consumes

| Foundation | Usage |
|------------|-------|
| resources | Compute allocation |
| registry | Tool and dependency versions |
| identity | Access control and secrets |
| storage | Environment-specific data |

## Engineering Concepts Used

- [Environments](../../10_ENVIRONMENTS/README.md)

## Open Questions

- Environment-as-code format?
- How do local dev environments differ from CI environments?
- Environment drift detection?
