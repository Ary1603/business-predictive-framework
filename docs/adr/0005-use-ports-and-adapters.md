# ADR-0005: Use Ports and Adapters

## Status

Proposed

## Context

The framework must process different external datasets without coupling reusable predictive components to specific source formats.

The M5 dataset requires specialized integration of sales, calendar, and price files.

## Decision

Define external data access and adaptation contracts within consuming modules.

Implement concrete readers, dataset adapters, and storage mechanisms behind those contracts.

## Alternatives Considered

- Direct CSV access from predictive components.
- Dataset-specific analytical pipelines.
- A single universal adapter containing source-specific conditional logic.

## Rationale

Ports and adapters isolate external data structures from reusable analytical and predictive behavior.

## Consequences

### Positive

- Improved dataset independence.
- Replaceable external implementations.
- Simplified testing with controlled adapters.
- Clear ownership of source-specific transformations.

### Negative

- Additional contracts and implementations are required.
- New dataset formats may require dedicated adapters.

## Implementation Guidelines

- Isolate M5-specific behavior within M5DataAdapter.
- Define DataReader and DataAdapter contracts within ingestion.
- Return standardized datasets.
- Validate source relationships before integration.
- Demonstrate reuse with a secondary compatible dataset.
