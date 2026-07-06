# Future Repository: code-review

**Status:** Planned  
**Phase:** 4

## Purpose

Provide pull request workflows, review interfaces, and merge governance.

## Scope

### In Scope

- Pull request creation and management
- Diff viewing and inline comments
- Review assignment and approval tracking
- Automated check integration (tests, lint, coverage)
- Merge execution via `git`
- Review policy enforcement via `governance`

### Out of Scope

- Git operations (see `git`)
- Test execution (see `testing`, but displays results)
- Chat or general communication (see `communication` foundation)

## Consumes

| Foundation | Usage |
|------------|-------|
| repositories | Branch and diff access |
| git | Merge operations |
| testing | Automated check results |
| communication | Review notifications |
| governance | Approval policies |
| identity | Author and reviewer attribution |
| orchestrator | Automated check execution |
| events | Review state changes |

## Engineering Concepts Used

- [Review Model](../../07_REVIEW_MODEL/README.md)
- [Quality domain](../../01_ENGINEERING_MODEL/DOMAINS.md#quality)

## Open Questions

- Web UI vs. CLI-first vs. API-only initially?
- How are review templates and checklists defined?
- Integration with `qualification` for merge gates?
