# Debug Model

Conceptual model for investigating and resolving software defects.

## Definition

**Debugging** is the systematic investigation of software behavior that deviates from intent, leading to identification and resolution of root causes.

## Core Concepts

### Defect

| Attribute | Description |
|-----------|-------------|
| Symptom | Observable incorrect behavior |
| Reproduction | Steps to trigger the defect |
| Severity | Impact on users and systems |
| Root cause | Underlying reason for the defect |
| Fix | Change that resolves the defect |

### Debug Session

An interactive or automated investigation of a running or post-mortem program state.

| Attribute | Description |
|-----------|-------------|
| Target | Process, test, or crash dump |
| Breakpoints | Execution pause points |
| Watches | Monitored values |
| Call stack | Current execution path |
| Variables | In-scope values at pause point |

### Breakpoint

A defined condition that pauses execution for inspection.

| Type | Description |
|------|-------------|
| Line | Pause at a source line |
| Conditional | Pause when expression is true |
| Watchpoint | Pause when variable changes |
| Exception | Pause on thrown exception |

### Stack Trace

Ordered list of function calls leading to the current execution point or crash.

| Frame | Contents |
|-------|----------|
| Function | Name and location |
| Source | File and line number |
| Variables | Local state (if available) |

## Debug Workflow

```
Report ──▶ Reproduce ──▶ Isolate ──▶ Diagnose ──▶ Fix ──▶ Verify
```

| Step | Activity | Domain |
|------|----------|--------|
| Report | Capture symptom and context | — |
| Reproduce | Confirm defect is repeatable | Tests |
| Isolate | Narrow to specific component | Debugging |
| Diagnose | Identify root cause | Debugging, reasoning |
| Fix | Author corrective change | Source |
| Verify | Confirm fix and no regression | Tests |

## Debug vs. Profiling

| Aspect | Debugging | Profiling |
|--------|-----------|-----------|
| Goal | Find correctness defects | Find performance issues |
| Trigger | Failure or unexpected behavior | Slow or resource-heavy behavior |
| Method | Breakpoints, inspection | Sampling, instrumentation |
| Output | Root cause, fix | Hot paths, optimization targets |

See Profiling domain in [DOMAINS.md](../01_ENGINEERING_MODEL/DOMAINS.md#profiling).

## Post-Mortem Analysis

Investigation of failures without live debugging.

| Input | Description |
|-------|-------------|
| Crash dump | Memory state at failure |
| Logs | Event sequence before failure |
| Traces | Distributed request paths |

Post-mortem analysis uses `memory` and `reasoning` foundations.

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| memory | Historical incidents and fixes |
| reasoning | Automated root cause analysis |
| events | Failure event correlation |
| identity | Who reported and fixed |

## Future Implementation

Debugger tooling belongs in the `debugging` future repository. This document defines concepts only.
