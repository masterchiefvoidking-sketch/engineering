# Release Model

Conceptual model for versioned, publishable software deliverables.

## Definition

A **release** is a named, versioned snapshot of software that has passed verification and is ready for consumption or deployment.

## Core Concepts

### Release

| Attribute | Description |
|-----------|-------------|
| Version | Semantic or calendar identifier |
| Artifacts | Built and packaged outputs |
| Changelog | Record of changes from prior release |
| Status | Draft, candidate, published, deprecated, retired |
| Timestamp | When published |
| Signer | Who authorized release (via `identity`, `governance`) |

### Version

| Scheme | Format | Example |
|--------|--------|---------|
| Semantic | MAJOR.MINOR.PATCH | 2.1.0 |
| Calendar | YYYY.MM.DD | 2026.07.06 |
| Sequential | Incrementing integer | 42 |

Version scheme is a `standards` foundation concern. Engineering acknowledges common schemes.

### Release Candidate

A pre-release artifact for final validation before publishing.

| Stage | Purpose |
|-------|---------|
| Alpha | Internal testing, incomplete features |
| Beta | Feature-complete, external testing |
| RC | Release candidate, final validation |

### Changelog

Human-readable record of changes. Shared with Documentation domain.

| Section | Content |
|---------|---------|
| Added | New features |
| Changed | Modifications to existing behavior |
| Fixed | Bug fixes |
| Removed | Deprecated features removed |
| Security | Security-related changes |

## Release Workflow

```
Verify ──▶ Version ──▶ Build ──▶ Package ──▶ Publish ──▶ Announce
```

| Step | Domain | Foundation |
|------|--------|------------|
| Verify | Tests, Quality | qualification |
| Version | Releases | registry |
| Build | Builds | storage |
| Package | Packages | registry |
| Publish | Releases | storage, events |
| Announce | Documentation | communication |

## Release Types

| Type | Trigger | Audience |
|------|---------|----------|
| Major | Breaking changes | All consumers |
| Minor | New features, backward compatible | All consumers |
| Patch | Bug fixes only | All consumers |
| Hotfix | Urgent production fix | Production consumers |
| Pre-release | Validation | Testers |

## Rollback

Reverting to a prior release when a published release causes problems.

| Concept | Description |
|---------|-------------|
| Rollback target | Prior known-good release version |
| Rollback trigger | Automated or manual decision |
| Rollback scope | Single service or full system |

Rollback execution belongs in future `deployment` repository.

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| registry | Version catalog |
| storage | Artifact persistence |
| events | Release published signaling |
| communication | Stakeholder notification |
| governance | Release authorization |
| qualification | Pre-release certification |

## Future Implementation

Release packaging and publishing logic belongs in future `packaging` and `deployment` repositories. Version concepts are defined here.
