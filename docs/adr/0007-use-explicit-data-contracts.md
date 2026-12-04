# ADR-0007: Use Explicit Data Contracts

## Status

Proposed

## Context

Multiple framework modules exchange datasets, analytical results, predictions, evaluation metrics, and business recommendations.

Implicit dictionary-based structures may introduce inconsistent assumptions and runtime errors.

## Decision

Use pandas DataFrames and Series for tabular data, typed dataclasses for structured results and metadata, and explicit validation functions for semantic and temporal constraints.

Use configurable dataset schemas to describe column semantics.

## Alternatives Considered

- Untyped dictionaries for all results.
- DataFrames without accompanying metadata.
- Mandatory validation frameworks for every internal object.

## Rationale

Explicit contracts improve traceability and interoperability while preserving efficient tabular data processing.

## Consequences

### Positive

- Clear module communication.
- Improved type checking.
- Explicit dataset semantics.
- Reduced dependence on hardcoded column names.

### Negative

- Contracts require versioning and maintenance.
- DataFrame contents require explicit runtime validation.
- Frozen dataclasses do not make contained DataFrames immutable.

## Implementation Guidelines

- Assign contracts to their owning modules.
- Validate structural, semantic, and temporal constraints.
- Document dataset mutation and ownership policies.
- Preserve valid zero-valued observations.
- Avoid unnecessary copies of large datasets.
