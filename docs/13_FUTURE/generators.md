# Future Repository: generators

**Status:** Planned  
**Phase:** 6

## Purpose

Generate source code, configuration, and project structure from templates and schemas.

## Scope

### In Scope

- Project scaffolding (new repository structure)
- Code generation from schemas (APIs, data models)
- Template management and variable substitution
- Generator discovery and execution
- Integration with `repositories` for committing generated output

### Out of Scope

- Build execution (see `build`)
- Documentation generation (see `documentation`, though related)
- AI code generation (may use `reasoning` foundation separately)

## Consumes

| Foundation | Usage |
|------------|-------|
| repositories | Output destination |
| standards | Generated code conventions |
| registry | Available generator catalog |

## Engineering Concepts Used

- [Generators domain](../../01_ENGINEERING_MODEL/DOMAINS.md#generators)
- [Source domain](../../01_ENGINEERING_MODEL/DOMAINS.md#source)
- [Repository Model](../../03_REPOSITORY_MODEL/README.md)

## Open Questions

- Generator definition format (template engine choice)?
- How is generated code marked to prevent hand-editing?
- Generator versioning and backward compatibility?
