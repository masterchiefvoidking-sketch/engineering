# Future Repository: repositories

**Status:** Planned  
**Phase:** 1  
**Priority:** High (after `git`)

## Purpose

Provide repository hosting, access control, and management beyond local git operations.

## Scope

### In Scope

- Remote repository creation and deletion
- Access control via `identity` and `governance`
- Repository metadata (description, visibility, default branch)
- Fork and mirror operations
- Integration with `search` for code discovery
- Web-accessible repository browsing (API, not full UI)

### Out of Scope

- Git protocol implementation (see `git`)
- CI/CD pipelines
- Package registry (see `packaging`)
- Issue tracking (separate kingdom if needed)

## Consumes

| Foundation | Usage |
|------------|-------|
| git | Underlying version control |
| identity | Authentication and authorization |
| governance | Repository policies |
| storage | Repository data persistence |
| search | Code and commit indexing |
| events | Repository lifecycle events |

## Engineering Concepts Used

- [Repository Model](../../03_REPOSITORY_MODEL/README.md)

## Open Questions

- Self-hosted vs. external hosting integration?
- Monorepo vs. polyrepo as default model?
- How do repository templates connect to `generators`?
