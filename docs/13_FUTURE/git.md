# Future Repository: git

**Status:** Planned  
**Phase:** 1  
**Priority:** Highest (recommended first implementation)

## Purpose

Provide version control operations: init, clone, commit, branch, merge, tag, diff, and log.

## Scope

### In Scope

- Local git repository operations
- Branch and tag management
- Diff and history inspection
- Remote fetch, push, pull (protocol-agnostic interface)
- Integration with `identity` for authorship
- Integration with `events` for commit and merge signaling

### Out of Scope

- Repository hosting (see `repositories`)
- Web UI for browsing code
- CI integration
- Code review (see `code-review`)

## Consumes

| Foundation | Usage |
|------------|-------|
| identity | Author and committer attribution |
| storage | Object store for git objects |
| events | Commit, push, merge events |

## Engineering Concepts Used

- [Repository Model](../../03_REPOSITORY_MODEL/README.md)
- [Source domain](../../01_ENGINEERING_MODEL/DOMAINS.md#source)

## Interfaces (Planned)

Contracts will be defined in the `contracts` foundation when implementation begins.

| Operation | Description |
|-----------|-------------|
| `init` | Create new repository |
| `clone` | Copy remote repository locally |
| `commit` | Record snapshot |
| `branch` | Create, list, switch branches |
| `merge` | Integrate branches |
| `tag` | Create version markers |
| `diff` | Compare states |
| `log` | View history |

## Open Questions

- Will this wrap existing git binary or implement protocol natively?
- How will large file storage integrate with `storage` foundation?
- What merge strategies will be supported initially?
