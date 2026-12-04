# ADR-0010: Adopt Temporal Evaluation

## Status

Proposed

## Context

The initial predictive task involves forecasting future product sales from historical time-series observations.

Random data partitioning may produce unrealistic performance estimates.

## Decision

Use chronological training and validation partitions, expanding-window backtesting, and a reserved final holdout.

Align evaluation horizons with the intended forecasting task.

## Alternatives Considered

- Random train-test splitting.
- Standard shuffled k-fold cross-validation.
- A single temporal validation partition.

## Rationale

Temporal evaluation reproduces the information availability constraints of real forecasting scenarios.

## Consequences

### Positive

- More realistic performance estimation.
- Evaluation across multiple forecast origins.
- Reduced risk of temporal leakage.
- Improved candidate comparison.

### Negative

- Increased computational cost.
- Additional partition management.
- Limited evaluation windows for short historical series.

## Implementation Guidelines

- Preserve chronological ordering.
- Exclude final holdout observations from model selection.
- Evaluate candidates using equivalent temporal windows.
- Record partition boundaries.
- Record final evaluation before refitting the selected model on all eligible history.
