# Documentation Model

Conceptual model for knowledge about software within the engineering domain.

## Definition

**Documentation** is structured knowledge that describes, explains, and guides the use, operation, and evolution of software.

## Core Concepts

### Document

| Attribute | Description |
|-----------|-------------|
| Title | Human-readable name |
| Type | Reference, guide, architecture, changelog |
| Audience | Developer, operator, end user |
| Format | Markdown, generated HTML, etc. |
| Location | Repository path or published URL |
| Version | Tied to software version or standalone |

### Document Types

| Type | Purpose | Audience |
|------|---------|----------|
| README | Project orientation | All |
| Reference | Precise API and config description | Developers |
| Guide | Task-oriented how-to | Developers, operators |
| Architecture | Design decisions and structure | Developers, architects |
| Changelog | Version history | All |
| Runbook | Operational procedures | Operators |
| ADR | Architecture decision record | Developers, architects |

### Generated Documentation

Documentation produced automatically from source.

| Source | Output |
|--------|--------|
| Code annotations | API reference |
| Schemas | Data model reference |
| Tests | Behavior examples |
| Build config | Build option reference |

Generated docs are regenerated on build. They are not hand-edited.

## Documentation Lifecycle

```
Author ──▶ Review ──▶ Publish ──▶ Maintain ──▶ Retire
```

| Phase | Activity |
|-------|----------|
| Author | Write or generate documentation |
| Review | Inspect for accuracy and clarity |
| Publish | Make available to audience |
| Maintain | Update as software evolves |
| Retire | Archive or mark deprecated |

## Documentation Locations

| Location | Scope | Example |
|----------|-------|---------|
| In-repository | Project-specific | This `engineering` repository |
| Published | Consumable URL | Future doc hosting |
| Generated | Build output | API reference site |

## Relationship to Other Domains

| Domain | Documentation Role |
|--------|-------------------|
| Source | Inline comments, docstrings |
| Reviews | Documentation changes reviewed alongside code |
| Releases | Changelog accompanies each release |
| Repositories | Docs live alongside code |

## Quality Criteria

| Criterion | Description |
|-----------|-------------|
| Accuracy | Matches current software behavior |
| Completeness | Covers all public interfaces |
| Clarity | Understandable by target audience |
| Currency | Updated when software changes |
| Discoverability | Findable via search |

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| search | Documentation discovery |
| storage | Published doc persistence |
| standards | Formatting and structure conventions |

## Future Implementation

Documentation generation and publishing belongs in the `documentation` future repository. Kingdom-level documentation (like this repository) is authored directly in markdown.

## Meta: This Repository

The `engineering` repository is itself a documentation-first artifact. It demonstrates the principle that concepts precede implementations.
