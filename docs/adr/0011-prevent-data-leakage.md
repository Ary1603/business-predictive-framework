# ADR-0011: Prevent Temporal Data Leakage

## Status

Proposed

## Context

Preprocessing, feature engineering, and multi-step forecasting may unintentionally expose models to information unavailable at the forecast origin.

Such exposure invalidates predictive performance estimates.

## Decision

Enforce point-in-time information availability throughout preprocessing, training, validation, and forecasting.

Fit stateful transformations independently within eligible training partitions.

## Alternatives Considered

- Preprocessing the complete dataset before partitioning.
- Generating all target-derived features without temporal restrictions.
- Using future observed targets during multi-step forecasting.

## Rationale

Predictive reliability requires that each forecast use only information that would have been available when the prediction was generated.

## Consequences

### Positive

- More trustworthy predictive evaluation.
- Improved methodological validity.
- Consistent training and inference behavior.

### Negative

- Increased implementation complexity.
- Additional feature availability metadata.
- Restrictions on future explanatory variables.

## Implementation Guidelines

- Generate lag and rolling features independently for each time series.
- Exclude current and future targets from historical features.
- Fit learned transformations using training observations only.
- Use future covariates only when their availability is established.
- Create independent fitted components for each evaluation fold.
- Test explicitly for temporal leakage.

## Related Decisions

- ADR-0010: Adopt Temporal Evaluation.
