# Environments

Conceptual model for execution contexts where software is built, tested, and run.

## Definition

An **environment** is a named configuration of variables, paths, resources, and dependencies that defines the context in which software operates.

## Core Concepts

### Environment

| Attribute | Description |
|-----------|-------------|
| Name | Unique identifier (dev, staging, prod) |
| Variables | Configuration key-value pairs |
| Paths | Executable and library search paths |
| Resources | Allocated CPU, memory, storage |
| Dependencies | Installed packages and tools |
| Secrets | Credentials (via `identity`, not stored here) |

### Environment Variable

A named configuration value available to processes in the environment.

| Type | Example |
|------|---------|
| Configuration | `LOG_LEVEL=debug` |
| Path | `PATH=/usr/local/bin` |
| Feature flag | `FEATURE_X_ENABLED=true` |
| Endpoint | `API_URL=https://api.example.com` |

Secrets management belongs to `identity` foundation. Engineering acknowledges variables exist; it does not store secrets.

## Environment Types

| Type | Purpose | Stability | Access |
|------|---------|-----------|--------|
| Development | Local authoring and debugging | Unstable | Developer |
| Integration | Shared merged changes | Moderately stable | Team |
| Staging | Pre-production validation | Stable | Team, QA |
| Production | Live serving | Highly stable | Restricted |
| CI | Automated build and test | Ephemeral | Automation |

## Environment Dimensions

Environments vary across multiple dimensions:

| Dimension | Description |
|-----------|-------------|
| Compute | Machine or container resources |
| Network | Connectivity and endpoints |
| Data | Database and storage backends |
| Configuration | Variable values |
| Toolchain | Installed compiler and tool versions |

## Environment Parity

Principle that environments should be as similar as practical to reduce "works on my machine" problems.

| Aspect | Dev → CI | CI → Staging | Staging → Prod |
|--------|----------|--------------|----------------|
| Toolchain versions | Should match | Should match | Must match |
| Dependencies | Should match | Should match | Must match |
| Configuration shape | Should match | Should match | Must match |
| Configuration values | May differ | May differ | Production values |
| Scale | Smaller | Moderate | Full |

## Container Relationship

Containers provide reproducible environment packaging. Container concepts are planned for the `containers` future repository.

```
┌─────────────────────────────────────┐
│           Environment              │
│  ┌───────────┐  ┌───────────────┐  │
│  │ Variables │  │  Toolchain    │  │
│  └───────────┘  └───────────────┘  │
│  ┌───────────────────────────────┐ │
│  │     Container (optional)      │ │
│  │  OS · libs · runtime · config │ │
│  └───────────────────────────────┘ │
└─────────────────────────────────────┘
```

## Foundation Dependencies

| Foundation | Usage |
|------------|-------|
| resources | Compute allocation |
| registry | Tool and image versions |
| identity | Access control per environment |
| storage | Environment-specific data |

## Future Implementation

| Concern | Repository |
|---------|------------|
| Environment provisioning | `environments` |
| Container images and runtime | `containers` |

This document defines concepts only.
