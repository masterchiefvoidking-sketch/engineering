# Engineering Domains

Fifteen domains define the engineering kingdom. Each entry describes purpose, scope, key concepts, and future implementation owner.

---

## Repositories

**Purpose:** Versioned containers for source code, configuration, and project metadata.

**Key Concepts:**
- Repository — a named, versioned collection of files with history
- Branch — a movable pointer to a line of development
- Commit — an immutable snapshot with authorship and message
- Remote — a reference to a repository hosted elsewhere
- Clone — a local copy of a remote repository

**Future Owner:** `repositories` (hosting), `git` (version control operations)

**Model:** [03_REPOSITORY_MODEL](../03_REPOSITORY_MODEL/README.md)

---

## Packages

**Purpose:** Distributable, versioned units of software consumed by other projects.

**Key Concepts:**
- Package — a named, versioned artifact with metadata
- Registry — a catalog of available packages
- Resolution — determining compatible package versions
- Lock file — pinned dependency versions for reproducibility
- Publish — making a package available to consumers

**Future Owner:** `packaging`

**Model:** [09_PACKAGE_MODEL](../09_PACKAGE_MODEL/README.md)

---

## Source

**Purpose:** The authored material that software is made from.

**Key Concepts:**
- Source file — human-readable code or configuration
- Module — a logical unit of source organization
- Entry point — where execution begins
- Asset — non-code files (images, schemas, templates)
- Generated code — output from generators, treated distinctly from hand-authored source

**Boundaries:** Source lives in repositories. Engineering defines what source *is*; repositories define how it is stored and versioned.

**Future Owner:** Conceptual only; storage via `repositories`, authoring via future IDE/workbench

---

## Builds

**Purpose:** Transform source into executable or deployable artifacts.

**Key Concepts:**
- Build — a single transformation run producing artifacts
- Build target — a named output (binary, library, image)
- Build cache — stored results to avoid redundant work
- Incremental build — rebuilding only what changed
- Build graph — dependencies between build targets

**Future Owner:** `build`

**Model:** [04_BUILD_MODEL](../04_BUILD_MODEL/README.md)

---

## Tests

**Purpose:** Verify that software behaves as intended.

**Key Concepts:**
- Test — a defined check with expected outcome
- Test suite — a collection of related tests
- Test run — execution of one or more suites producing results
- Coverage — measure of code exercised by tests
- Fixture — controlled inputs for deterministic testing

**Future Owner:** `testing`

**Model:** [05_TEST_MODEL](../05_TEST_MODEL/README.md)

---

## Releases

**Purpose:** Versioned, distributable deliverables of software.

**Key Concepts:**
- Release — a named, versioned snapshot ready for consumption
- Version — semantic or calendar identifier
- Changelog — record of changes in a release
- Release candidate — pre-release validation artifact
- Rollback — reverting to a prior release

**Future Owner:** `deployment` (delivery), conceptual model here

**Model:** [06_RELEASE_MODEL](../06_RELEASE_MODEL/README.md)

---

## Documentation

**Purpose:** Knowledge that describes, explains, and guides use of software.

**Key Concepts:**
- Reference — precise description of APIs and configuration
- Guide — narrative explanation of how to accomplish tasks
- Architecture doc — design decisions and system structure
- Changelog — history of changes (shared with releases)
- Generated docs — output from source annotations

**Future Owner:** `documentation`

**Model:** [11_DOCUMENTATION](../11_DOCUMENTATION/README.md)

---

## Dependencies

**Purpose:** Relationships between software artifacts that must be resolved for builds and runtime.

**Key Concepts:**
- Direct dependency — explicitly declared requirement
- Transitive dependency — requirement introduced by a dependency
- Version constraint — acceptable version range
- Dependency graph — full tree of relationships
- Conflict — incompatible version requirements

**Boundaries:** Dependency *concepts* live here. Resolution and fetching live in `packaging` and `build`.

---

## Reviews

**Purpose:** Human and automated inspection of changes before integration.

**Key Concepts:**
- Review — structured examination of a proposed change
- Reviewer — person or agent performing inspection
- Approval — explicit consent to proceed
- Comment — feedback requiring response
- Review gate — requirement that review pass before merge

**Future Owner:** `code-review`

**Model:** [07_REVIEW_MODEL](../07_REVIEW_MODEL/README.md)

---

## Quality

**Purpose:** Assurance that software meets fitness-for-purpose criteria.

**Key Concepts:**
- Quality gate — pass/fail checkpoint in a workflow
- Metric — measurable indicator (coverage, complexity, lint count)
- Threshold — minimum acceptable metric value
- Quality report — aggregated results across metrics
- Certification — formal attestation via `qualification` foundation

**Boundaries:** Quality *criteria* defined here. Measurement via `testing`, `build` (linters), and `qualification`.

---

## Debugging

**Purpose:** Investigation and resolution of defects in running or built software.

**Key Concepts:**
- Defect — behavior that deviates from intent
- Breakpoint — execution pause at a defined location
- Stack trace — call sequence at point of failure
- Watch — monitored value during execution
- Root cause — underlying reason for a defect

**Future Owner:** `debugging`

**Model:** [08_DEBUG_MODEL](../08_DEBUG_MODEL/README.md)

---

## Profiling

**Purpose:** Measurement of runtime behavior to identify performance characteristics.

**Key Concepts:**
- Profile — collection of performance measurements
- Hot path — code consuming disproportionate resources
- Allocation — memory usage tracking
- Flame graph — visual representation of time spent
- Benchmark — controlled performance measurement

**Future Owner:** `profiling`

**Boundaries:** Profiling *concepts* here. Execution via `debugging` and `testing` (benchmarks).

---

## Toolchains

**Purpose:** The collection of tools that transform, analyze, and verify source.

**Key Concepts:**
- Compiler — source-to-artifact transformation
- Linter — style and error detection without execution
- Formatter — automatic style normalization
- Type checker — static analysis of types
- Tool version — pinned toolchain component versions

**Boundaries:** Toolchain *composition* defined here. Individual tools live in their respective future repositories.

---

## Generators

**Purpose:** Automated creation of source, configuration, or project structure from templates or schemas.

**Key Concepts:**
- Template — pattern with substitution points
- Scaffold — initial project structure
- Code generation — producing source from models
- Schema — machine-readable structure definition
- Generator run — single execution producing outputs

**Future Owner:** `generators`

**Plan:** [13_FUTURE/generators.md](../13_FUTURE/generators.md)

---

## Environments

**Purpose:** Execution contexts in which software is built, tested, or run.

**Key Concepts:**
- Environment — named configuration of variables, paths, and resources
- Development — local authoring context
- Integration — shared context for merged changes
- Staging — pre-production validation context
- Production — live serving context

**Future Owner:** `environments`, `containers`

**Model:** [10_ENVIRONMENTS](../10_ENVIRONMENTS/README.md)

---

## Domain Interaction Matrix

| Domain | Depends On | Consumed By |
|--------|-----------|-------------|
| Repositories | identity, storage | Source, Reviews |
| Source | Repositories | Builds, Tests, Documentation |
| Builds | Source, Dependencies, Toolchains, Environments | Releases, Packages |
| Tests | Source, Builds, Environments | Quality, Reviews |
| Reviews | Repositories, identity | Releases |
| Quality | Tests, Builds | Releases |
| Packages | Builds, Dependencies | Releases |
| Releases | Builds, Tests, Quality, Packages | Deployment (future) |
| Documentation | Source | All domains |
| Debugging | Source, Builds, Environments | Quality |
| Profiling | Source, Builds, Environments | Quality |
| Generators | Source, Toolchains | Repositories |
| Environments | resources, registry | Builds, Tests, Debugging |
