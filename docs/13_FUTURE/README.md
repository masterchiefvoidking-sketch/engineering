# Future Repositories

Planned engineering tool repositories. These are **plans only** — nothing is implemented here.

## Repository Index

| Repository | Purpose | Phase | Detail |
|------------|---------|-------|--------|
| [git](git.md) | Version control operations | 1 | [git.md](git.md) |
| [repositories](repositories.md) | Repository hosting and management | 1 | [repositories.md](repositories.md) |
| [build](build.md) | Build execution and caching | 2 | [build.md](build.md) |
| [testing](testing.md) | Test execution and reporting | 2 | [testing.md](testing.md) |
| [packaging](packaging.md) | Package resolution and publishing | 3 | [packaging.md](packaging.md) |
| [deployment](deployment.md) | Deployment orchestration | 5 | [deployment.md](deployment.md) |
| [documentation](documentation.md) | Doc generation and publishing | 6 | [documentation.md](documentation.md) |
| [terminal](terminal.md) | Interactive shell and REPL | 6 | [terminal.md](terminal.md) |
| [containers](containers.md) | Container images and runtime | 5 | [containers.md](containers.md) |
| [environments](environments.md) | Environment provisioning | 5 | [environments.md](environments.md) |
| [code-review](code-review.md) | Pull request and review tooling | 4 | [code-review.md](code-review.md) |
| [debugging](debugging.md) | Debugger integration | 6 | [debugging.md](debugging.md) |
| [profiling](profiling.md) | Performance profiling tools | 6 | [profiling.md](profiling.md) |
| [generators](generators.md) | Scaffolding and code generation | 6 | [generators.md](generators.md) |

## What These Repositories Will Do

Each future repository will:

1. Implement one focused engineering capability
2. Consume ecosystem foundations (not reimplement them)
3. Follow contracts defined in the `contracts` foundation
4. Conform to standards from the `standards` foundation
5. Emit events through the `events` foundation
6. Register artifacts in the `registry` foundation

## What These Repositories Will Not Do

- Replace the engineering kingdom's conceptual role
- Absorb responsibilities from other kingdoms
- Ship as part of this repository

## Selection Criteria for Next Repository

When choosing which repository to build next:

| Criterion | Weight |
|-----------|--------|
| Unblocks the most downstream tools | High |
| Minimal foundation dependencies | Medium |
| Clear, bounded scope | High |
| Can be useful standalone | Medium |

Based on these criteria, **`git`** is the recommended first implementation repository.
