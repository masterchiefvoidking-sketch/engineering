# Engineering Workflows

Workflows describe how work moves through engineering domains. These are conceptual descriptions, not executable pipelines.

## Primary Workflows

### 1. Develop

Author and validate changes locally.

```
Intent → Source → Repository (commit) → Build (local) → Test (local)
```

| Step | Domain | Foundation |
|------|--------|------------|
| Author code | Source | identity |
| Commit changes | Repositories | storage, events |
| Build locally | Builds | resources |
| Test locally | Tests | resources |

### 2. Review

Submit changes for inspection before integration.

```
Repository (branch) → Review → Approval/Rejection
```

| Step | Domain | Foundation |
|------|--------|------------|
| Open review | Reviews | communication |
| Inspect changes | Reviews | identity |
| Run automated checks | Quality, Tests | orchestrator |
| Approve or request changes | Reviews | governance, identity |

### 3. Integrate

Merge approved changes into shared branches.

```
Approved Review → Merge → Integration Branch
```

| Step | Domain | Foundation |
|------|--------|------------|
| Merge | Repositories | events |
| Trigger integration build | Builds | orchestrator, events |
| Run integration tests | Tests | orchestrator |

### 4. Verify

Confirm integrated changes meet quality gates.

```
Integration → Full Test Suite → Quality Gates → Pass/Fail
```

| Step | Domain | Foundation |
|------|--------|------------|
| Execute tests | Tests | resources, orchestrator |
| Measure metrics | Quality | qualification |
| Certify | Quality | qualification |

### 5. Release

Package and publish versioned deliverables.

```
Verified Integration → Package → Version → Publish → Release
```

| Step | Domain | Foundation |
|------|--------|------------|
| Build release artifacts | Builds | storage |
| Create package | Packages | registry |
| Assign version | Releases | registry |
| Publish | Releases | storage, events, communication |

### 6. Maintain

Respond to defects and performance issues in deployed software.

```
Defect Report → Debug → Fix → Test → Review → Release
```

| Step | Domain | Foundation |
|------|--------|------------|
| Investigate | Debugging | memory, reasoning |
| Profile if needed | Profiling | resources |
| Fix and verify | Source, Tests | identity |
| Release patch | Releases | orchestrator |

## Workflow Coordination

The `orchestrator` foundation coordinates multi-step workflows. Engineering defines *what* steps exist; orchestrator defines *how* they chain.

```
┌─────────┐    events    ┌──────────────┐
│  Build  │─────────────▶│ Orchestrator │
└─────────┘              └──────┬───────┘
                                │ triggers
┌─────────┐    events    ┌──────▼───────┐
│  Test   │◀─────────────│  Next Step   │
└─────────┘              └──────────────┘
```

## Gates

Quality gates block workflow progression when criteria are not met.

| Gate | Location | Criteria (examples) |
|------|----------|---------------------|
| Local | Develop | Build succeeds, unit tests pass |
| Review | Review | Approval received, lint clean |
| Integration | Integrate | Integration tests pass |
| Release | Release | Full suite pass, coverage threshold, qualification certified |

Gates are defined here. Enforcement will be implemented in future tool repositories with `qualification` foundation integration.
