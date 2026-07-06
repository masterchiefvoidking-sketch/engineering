# Review Model

Conceptual model for inspecting changes before integration.

## Definition

A **review** is a structured examination of a proposed change, performed by humans and/or automated agents, producing feedback and an approval decision.

## Core Concepts

### Review

| Attribute | Description |
|-----------|-------------|
| ID | Unique review identifier |
| Subject | Changes under review (commits, diff) |
| Author | Who proposed the change |
| Reviewers | Who examines the change |
| Status | Open, approved, changes requested, rejected |
| Comments | Feedback threads |
| Checks | Automated validation results |

### Reviewer

A person or agent performing inspection.

| Type | Focus |
|------|-------|
| Peer | Code quality, correctness, style |
| Owner | Architectural fit, scope |
| Security | Vulnerability assessment |
| Automated | Lint, test, coverage, policy |

### Comment

Feedback attached to a specific location or the review as a whole.

| Type | Description |
|------|-------------|
| Inline | Attached to a line of code |
| General | About the change overall |
| Suggestion | Proposed code modification |
| Question | Seeking clarification |

### Approval

Explicit consent to proceed with integration.

| Level | Meaning |
|-------|---------|
| Approve | Ready to merge |
| Comment | Feedback without blocking |
| Request changes | Must address before merge |
| Reject | Should not be merged |

## Review Workflow

```
Propose ──▶ Assign ──▶ Inspect ──▶ Discuss ──▶ Decide ──▶ Integrate
```

| Step | Activity | Foundation |
|------|----------|------------|
| Propose | Open review for a branch | communication |
| Assign | Request reviewers | identity |
| Inspect | Examine diff, run checks | orchestrator |
| Discuss | Comment threads | communication |
| Decide | Approve or request changes | governance |
| Integrate | Merge on approval | events |

## Review Gates

Requirements that must be satisfied before merge.

| Gate | Source |
|------|--------|
| Approval count | governance policy |
| Tests pass | testing (future) |
| Coverage threshold | quality |
| Lint clean | build (future) |
| No unresolved threads | review policy |
| Qualification certified | qualification foundation |

## Automated Review

Automated checks supplement human review.

| Check | Domain |
|-------|--------|
| Static analysis | Toolchains |
| Test execution | Tests |
| Coverage diff | Quality |
| Dependency audit | Dependencies |
| Policy compliance | governance, standards |

Automated results appear in the review but do not replace human judgment for complex changes.

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| identity | Author and reviewer attribution |
| communication | Notifications and comment threads |
| governance | Approval policies |
| orchestrator | Automated check execution |
| events | Review state changes |

## Future Implementation

Review tooling belongs in the `code-review` future repository. This document defines concepts only.
