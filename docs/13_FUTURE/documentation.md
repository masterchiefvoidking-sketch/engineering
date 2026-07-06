# Future Repository: documentation

**Status:** Planned  
**Phase:** 6

## Purpose

Generate, publish, and maintain documentation from source and repositories.

## Scope

### In Scope

- API reference generation from source annotations
- Documentation site building
- Changelog generation from commits
- Published documentation hosting via `storage`
- Documentation search via `search` foundation
- Versioned documentation per release

### Out of Scope

- Kingdom-level conceptual docs (authored directly, like this repository)
- Code review of documentation (see `code-review`)
- General knowledge management (separate kingdom)

## Consumes

| Foundation | Usage |
|------------|-------|
| repositories | Source and doc file access |
| build | Doc build pipeline |
| storage | Published site hosting |
| search | Documentation indexing |
| standards | Formatting conventions |

## Engineering Concepts Used

- [Documentation Model](../../11_DOCUMENTATION/README.md)

## Open Questions

- Static site generator choice or custom?
- How do generated and hand-authored docs merge?
- Multi-version doc sites for library consumers?
