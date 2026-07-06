# Software Lifecycle

The software lifecycle describes phases software passes through from conception to retirement.

## Lifecycle Phases

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ Conceive │──▶│  Design  │──▶│ Implement│──▶│  Verify  │──▶│  Release │──▶│ Operate  │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └────┬─────┘
                                                                                  │
                     ┌──────────┐   ┌──────────┐   ┌──────────┐                  │
                     │ Retire   │◀──│  Evolve  │◀──│ Maintain │◀─────────────────┘
                     └──────────┘   └──────────┘   └──────────┘
```

## Phase Definitions

### Conceive

**Purpose:** Identify a need and define intent.

| Activity | Domain | Output |
|----------|--------|--------|
| Define requirements | Documentation | Requirements doc |
| Assess feasibility | — | Decision record |
| Plan scope | Roadmap | Scope definition |

**Foundation:** governance (approval to proceed), memory (prior art)

### Design

**Purpose:** Structure the solution before implementation.

| Activity | Domain | Output |
|----------|--------|--------|
| Architecture design | Documentation | Architecture doc |
| API design | Documentation | Contract definitions |
| Dependency planning | Dependencies | Dependency manifest |

**Foundation:** contracts, standards, reasoning

### Implement

**Purpose:** Author source and commit to repositories.

| Activity | Domain | Output |
|----------|--------|--------|
| Author source | Source | Source files |
| Scaffold projects | Generators | Project structure |
| Commit changes | Repositories | Commits |
| Write docs | Documentation | Guides, references |

**Foundation:** identity, storage

### Verify

**Purpose:** Confirm software meets requirements and quality standards.

| Activity | Domain | Output |
|----------|--------|--------|
| Build | Builds | Artifacts |
| Test | Tests | Test results |
| Review | Reviews | Approval |
| Measure quality | Quality | Quality report |

**Foundation:** orchestrator, qualification, resources

### Release

**Purpose:** Package and publish versioned deliverables.

| Activity | Domain | Output |
|----------|--------|--------|
| Version | Releases | Version tag |
| Package | Packages | Distributable artifacts |
| Document changes | Documentation | Changelog |
| Publish | Releases | Published release |

**Foundation:** registry, storage, events, communication

### Operate

**Purpose:** Run software in target environments.

| Activity | Domain | Output |
|----------|--------|--------|
| Deploy | Environments | Running instance |
| Monitor | — | Operational metrics |

**Note:** Deployment implementation is out of scope. Operate phase is acknowledged for lifecycle completeness.

**Future Owner:** `deployment`, `environments`, `containers`

### Maintain

**Purpose:** Fix defects and address operational issues.

| Activity | Domain | Output |
|----------|--------|--------|
| Debug | Debugging | Root cause analysis |
| Profile | Profiling | Performance report |
| Patch | Source, Releases | Fix release |

**Foundation:** memory, reasoning, events

### Evolve

**Purpose:** Extend or improve software based on feedback.

| Activity | Domain | Output |
|----------|--------|--------|
| Gather feedback | — | Enhancement requests |
| Plan changes | Roadmap | Updated scope |
| Implement | Source | New features |

Returns to Design or Implement phases as appropriate.

### Retire

**Purpose:** Decommission software no longer needed.

| Activity | Domain | Output |
|----------|--------|--------|
| Deprecation notice | Documentation, Releases | Deprecation announcement |
| Migration guidance | Documentation | Migration guide |
| Archive | Repositories | Archived repository |

**Foundation:** communication, governance

## Lifecycle ↔ Domain Mapping

| Phase | Primary Domains |
|-------|----------------|
| Conceive | Documentation |
| Design | Documentation, Dependencies |
| Implement | Source, Repositories, Generators |
| Verify | Builds, Tests, Reviews, Quality |
| Release | Releases, Packages |
| Operate | Environments |
| Maintain | Debugging, Profiling |
| Evolve | All domains |
| Retire | Documentation, Repositories, Releases |

## Branching Strategies (Conceptual)

Engineering acknowledges common branching models without prescribing implementation:

| Model | Description | Best For |
|-------|-------------|----------|
| Trunk-based | Short-lived branches, frequent integration | Continuous delivery |
| GitFlow | Long-lived develop and release branches | Scheduled releases |
| Feature branches | One branch per feature, merge to main | Isolated features |

Implementation belongs in `git` and `repositories` future repositories.
