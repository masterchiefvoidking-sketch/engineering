# Repository Model

Conceptual model for versioned source containers.

## Definition

A **repository** is a named, versioned collection of files with complete change history, authorship metadata, and branching capability.

## Core Concepts

### Repository

| Attribute | Description |
|-----------|-------------|
| Name | Unique identifier within an organization or ecosystem |
| Root | Top-level directory containing all tracked files |
| History | Ordered sequence of commits |
| Remotes | References to copies hosted elsewhere |

### Branch

A movable pointer to a line of development. Branches enable parallel work without interference.

| Type | Purpose |
|------|---------|
| Main | Primary integration line |
| Feature | Isolated development of a single change |
| Release | Stabilization before publishing |
| Hotfix | Urgent fix to production |

### Commit

An immutable snapshot of repository state at a point in time.

| Attribute | Description |
|-----------|-------------|
| Hash | Content-addressed identifier |
| Author | Who wrote the changes (via `identity`) |
| Timestamp | When the commit was created |
| Message | Human-readable description of changes |
| Parent(s) | Prior commit(s) in history |

### Remote

A named reference to a repository hosted on another system.

| Operation | Description |
|-----------|-------------|
| Clone | Create local copy from remote |
| Fetch | Download remote changes without merging |
| Push | Upload local commits to remote |
| Pull | Fetch and merge remote changes |

## Repository Types

| Type | Contents | Example |
|------|----------|---------|
| Application | Runnable software | Web app, CLI tool |
| Library | Reusable code consumed by others | Shared utilities |
| Documentation | Docs-only content | Kingdom foundations |
| Meta | Configuration for other repos | Monorepo root |
| Tool | Engineering tool implementation | Future `build` repo |

## Repository Layout (Conceptual)

Engineering does not mandate a specific layout but acknowledges common patterns:

```
repository/
├── source/          # Authored code
├── tests/           # Verification code
├── docs/            # Documentation
├── config/          # Build and tool configuration
└── metadata         # Name, version, dependencies
```

Actual layout standards will be defined in `standards` foundation and enforced by future tools.

## Relationships

```
┌─────────────┐     contains     ┌─────────────┐
│ Repository  │─────────────────▶│   Source    │
└──────┬──────┘                  └─────────────┘
       │
       │ has
       ▼
┌─────────────┐     triggers     ┌─────────────┐
│   Branch    │─────────────────▶│   Review    │
└─────────────┘                  └─────────────┘
```

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| identity | Author and committer attribution |
| storage | Repository hosting and persistence |
| events | Push, merge, and tag events |
| search | Code and commit search |
| governance | Branch protection and merge policies |

## Future Implementation

| Concern | Repository |
|---------|------------|
| Git operations (clone, commit, merge) | `git` |
| Hosting, permissions, web UI | `repositories` |

This document defines concepts only. No git commands or hosting configuration exist here.
