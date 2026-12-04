# ADR-0013: Separate Forecasting from Business Decisions

## Status

Proposed

## Context

The framework must transform predictive outputs into actionable organizational recommendations.

Different organizations may require different decision rules despite using equivalent forecasting models.

The M5 dataset does not provide actual inventory positions or complete replenishment constraints.

## Decision

Implement business recommendations through independent decision strategies that consume forecasting results and explicit business context.

Use simulated inventory replenishment as the initial decision strategy.

## Alternatives Considered

- Embedding business rules inside predictive models.
- Producing forecasts without business recommendations.
- Implementing a complete inventory optimization system within the MVP.

## Rationale

Separating prediction from decision-making preserves model reuse and makes business assumptions explicit.

## Consequences

### Positive

- Reusable predictive models.
- Replaceable business decision strategies.
- Transparent recommendation assumptions.
- Improved separation of technical and organizational concerns.

### Negative

- Business strategies require additional contextual information.
- Simulated recommendations cannot establish real operational effectiveness.

## Implementation Guidelines

- Keep decision strategies independent of model training.
- Represent inventory assumptions explicitly.
- Identify simulated recommendations.
- Treat observed sales as a proxy for demand.
- Do not claim validated inventory optimization without supporting operational data.
