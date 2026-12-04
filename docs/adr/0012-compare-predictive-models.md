# ADR-0012: Compare Baseline and Machine Learning Models

## Status

Proposed

## Context

The framework must demonstrate whether predictive models provide useful performance relative to simple forecasting approaches.

The M5 dataset contains numerous zero-valued sales observations and potentially intermittent demand patterns.

## Decision

Compare at least one naive forecasting baseline against at least one supervised machine learning model.

Use configurable evaluation metrics and deterministic model selection criteria.

Initial candidates include Naive, Seasonal Naive, and Random Forest.

## Alternatives Considered

- Evaluating a single machine learning model.
- Selecting models based on training performance.
- Introducing deep learning models as an initial requirement.

## Rationale

Baseline comparison establishes a meaningful reference and helps determine whether additional model complexity is justified.

## Consequences

### Positive

- Interpretable performance comparisons.
- Evidence-based model selection.
- Support for interchangeable predictive implementations.

### Negative

- Additional training and evaluation cost.
- Metric selection may influence candidate rankings.
- Complex models are not guaranteed to outperform baselines.

## Implementation Guidelines

- Compare candidates using equivalent evaluation windows.
- Support MAE, RMSE, WAPE, and forecast bias.
- Represent undefined metric values explicitly.
- Avoid MAPE as the primary metric for zero-heavy datasets.
- Record the primary selection metric and tie-breaking policy.
- Keep the baseline eligible for selection when it performs best.

## Related Decisions

- ADR-0010: Adopt Temporal Evaluation.
- ADR-0011: Prevent Temporal Data Leakage.
