# ADR-0008: Adopt Configuration-Driven Execution

## Status

Proposed

## Context

Framework executions must support different datasets, model parameters, forecasting horizons, evaluation strategies, and business assumptions without modifying reusable source code.

## Decision

Use external YAML configuration files, safe YAML parsing, and typed configuration validation through Pydantic.

Resolve concrete components through explicitly registered identifiers.

## Alternatives Considered

- Hardcoded execution parameters.
- Python scripts as the primary configuration mechanism.
- Command-line arguments for every parameter.
- Untyped configuration dictionaries.

## Rationale

External configuration supports reproducible experiments, reusable execution workflows, and separation between framework implementation and case-study parameters.

## Consequences

### Positive

- Configurable analytical workflows.
- Improved experiment reproducibility.
- Early configuration validation.
- Reduced source code changes between executions.

### Negative

- Configuration schemas require maintenance.
- YAML parsing and Pydantic introduce dependencies.
- Cross-field validation requires additional implementation.

## Implementation Guidelines

- Include a configuration schema version.
- Reject unsupported component identifiers.
- Validate required parameters and compatible combinations.
- Avoid arbitrary executable configuration.
- Persist the resolved configuration for each execution.
- Provide components only with their required parameters.
