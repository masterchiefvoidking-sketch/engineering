# Future Repository: deployment

**Status:** Planned  
**Phase:** 5

## Purpose

Orchestrate delivery of releases to target environments.

## Scope

### In Scope

- Deployment pipeline definition
- Environment-targeted rollout
- Rollback capability
- Deployment status and health checks
- Integration with `orchestrator` for multi-step deploys
- Release artifact consumption from `packaging`

### Out of Scope

- Build and test (upstream)
- Container image building (see `containers`)
- Environment provisioning (see `environments`)
- Infrastructure as code (may be separate kingdom)

## Consumes

| Foundation | Usage |
|------------|-------|
| packaging | Release artifacts |
| containers | Container-based deployment |
| environments | Target environments |
| orchestrator | Deployment coordination |
| events | Deployment lifecycle events |
| communication | Stakeholder notification |
| governance | Deployment authorization |

## Engineering Concepts Used

- [Release Model](../../06_RELEASE_MODEL/README.md)
- [Environments](../../10_ENVIRONMENTS/README.md)

## Open Questions

- Blue-green vs. canary vs. rolling deployment strategies?
- How does deployment interact with `qualification` gates?
- GitOps model — deployment driven by repository changes?
