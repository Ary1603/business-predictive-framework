# ADR-0002: Adopt uv and src Layout

## Status

Accepted

## Context

The framework requires consistent dependency management, isolated development environments, reproducible installations, and an installable Python package.

## Decision

Use uv for project and dependency management, pyproject.toml for project configuration, uv.lock for dependency resolution, and the src layout for package organization.

## Alternatives Considered

- pip and manually managed requirements files.
- Poetry.
- Flat repository package layout.

## Rationale

The selected approach provides integrated environment management and separates installable source code from development resources.

## Consequences

### Positive

- Reproducible dependency resolution.
- Consistent development environments.
- Clear package boundaries.
- Reduced accidental imports from the repository root.

### Negative

- Contributors must become familiar with uv.
- Lockfile updates require deliberate management.

## Implementation Guidelines

- Commit pyproject.toml and uv.lock.
- Exclude virtual environments from version control.
- Execute development commands through uv run.
- Keep datasets and generated artifacts outside the source package.
