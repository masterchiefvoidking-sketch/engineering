# Future Repository: terminal

**Status:** Planned  
**Phase:** 6

## Purpose

Provide an interactive shell and REPL for developer workflows.

## Scope

### In Scope

- Command execution in environment context
- Integration with git, build, test commands
- Scripting and automation support
- History and completion
- Session management

### Out of Scope

- Full IDE (separate, much later)
- Container runtime (see `containers`)
- Remote execution (may use `environments`)

## Consumes

| Foundation | Usage |
|------------|-------|
| environments | Execution context |
| identity | User session |
| events | Command execution events |

## Engineering Concepts Used

- [Environments](../../10_ENVIRONMENTS/README.md)
- [Workflows](../../01_ENGINEERING_MODEL/WORKFLOWS.md)

## Open Questions

- Standalone terminal app or integration layer for other tools?
- How does terminal discover available engineering commands?
- Cross-platform shell compatibility strategy?
