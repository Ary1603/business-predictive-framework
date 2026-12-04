# ADR-0009: Use a Pipeline Orchestrator

## Status

Proposed

## Context

The framework must coordinate ingestion, preprocessing, exploration, feature engineering, predictive modeling, evaluation, business decisions, and reporting.

Temporal evaluation requires repeated training and prediction workflows.

## Decision

Use an application-level pipeline orchestrator with explicitly injected components.

Delegate repeated training and forecasting experiments to the evaluation workflow.

## Alternatives Considered

- Independent scripts for each processing stage.
- A single function containing all analytical operations.
- External distributed workflow orchestration platforms.
- A strictly linear pipeline without evaluation sub-workflows.

## Rationale

Explicit orchestration provides execution consistency while allowing specialized modules to retain their responsibilities.

## Consequences

### Positive

- Centralized execution lifecycle.
- Improved traceability.
- Replaceable processing components.
- Consistent error handling.

### Negative

- Orchestration logic requires careful maintenance.
- Complex evaluation workflows cannot be represented as a simple linear sequence.

## Implementation Guidelines

- Keep predictive algorithms outside the orchestrator.
- Track execution stages and outcomes.
- Inject dependencies explicitly.
- Delegate temporal experiments to evaluation components.
- Separate artifact persistence from analytical computation.
