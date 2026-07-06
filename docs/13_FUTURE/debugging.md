# Future Repository: debugging

**Status:** Planned  
**Phase:** 6

## Purpose

Provide debugger integration for investigating software defects.

## Scope

### In Scope

- Breakpoint management (set, clear, conditional)
- Execution control (continue, step, pause)
- Variable inspection and watch expressions
- Stack trace navigation
- Multi-language debugger adapter protocol
- Post-mortem crash dump analysis

### Out of Scope

- Test execution (see `testing`)
- Profiling (see `profiling`, though related)
- Log aggregation (separate concern)

## Consumes

| Foundation | Usage |
|------------|-------|
| repositories | Source file access for breakpoints |
| environments | Debug target process |
| memory | Historical incident context |
| reasoning | Automated root cause suggestions |
| events | Breakpoint hit and crash events |

## Engineering Concepts Used

- [Debug Model](../../08_DEBUG_MODEL/README.md)

## Open Questions

- Debug adapter protocol — existing standard or custom?
- Remote debugging support from the start?
- Integration with `terminal` for interactive sessions?
