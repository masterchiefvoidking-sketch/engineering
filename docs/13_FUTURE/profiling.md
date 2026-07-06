# Future Repository: profiling

**Status:** Planned  
**Phase:** 6

## Purpose

Measure runtime performance to identify bottlenecks and optimization opportunities.

## Scope

### In Scope

- CPU profiling (sampling and instrumentation)
- Memory allocation profiling
- Flame graph generation
- Benchmark execution and comparison
- Profile result storage and comparison over time

### Out of Scope

- Debugging (see `debugging`)
- Production monitoring/APM (may be separate)
- Load testing (may be part of `testing`)

## Consumes

| Foundation | Usage |
|------------|-------|
| environments | Profile target process |
| storage | Profile data persistence |
| resources | Profiling overhead allocation |
| reasoning | Automated hotspot analysis |

## Engineering Concepts Used

- [Profiling domain](../../01_ENGINEERING_MODEL/DOMAINS.md#profiling)
- [Test Model](../../05_TEST_MODEL/README.md) (benchmarks)

## Open Questions

- Continuous profiling vs. on-demand only?
- How do benchmarks integrate with `testing` CI runs?
- Profile comparison across releases?
