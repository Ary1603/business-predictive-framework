# ADR-0016: Adopt a Minimum Viable Architecture

## Status

Accepted

## Date

2026-12-04

## Context

The Business Predictive Framework is a personal and academic project intended to demonstrate a functional, modular Python framework for transforming business data into reliable predictive analyses and organizational recommendations.

The initial architecture introduced multiple abstractions and infrastructure components intended to support long-term extensibility.

However, implementing all proposed components before delivering functional predictive capabilities would increase development complexity and delay the completion of the MVP.

## Decision

Adopt a Minimum Viable Architecture (MVA) focused on satisfying the functional and methodological requirements of the project.

Retain the modular monolith architecture while introducing abstractions incrementally, based on concrete implementation requirements.

## MVP Components

The initial implementation will prioritize:

- Data ingestion.
- Data preprocessing.
- Exploratory data analysis and visualization.
- Feature engineering.
- Predictive modeling.
- Temporal model evaluation.
- Business decision strategies.
- Result reporting.
- Pipeline orchestration.
- Automated testing.

## Deferred Components

The following components are deferred until justified by functional requirements:

- Dedicated core package.
- Custom exception hierarchy.
- Centralized logging infrastructure.
- Component registries.
- Complex dependency composition mechanisms.
- Dedicated artifact storage abstractions.
- Model repositories.
- Unnecessary factories and service layers.

## Alternatives Considered

- Implementing the complete originally proposed architecture.
- Developing a notebook-only analytical solution.
- Implementing a simplified modular framework incrementally.

## Rationale

The selected approach preserves modularity, reusability, maintainability, and predictive reliability while reducing unnecessary implementation complexity.

Architectural abstractions should address demonstrated requirements rather than speculative future needs.

## Consequences

### Positive

- Faster delivery of functional capabilities.
- Reduced implementation complexity.
- Greater focus on academic objectives.
- Easier incremental testing.
- Lower maintenance overhead.

### Negative

- Additional refactoring may be required in future versions.
- Some advanced extensibility mechanisms will not be available initially.
- Existing architecture documents require interpretation according to the revised MVP scope.

## Implementation Guidelines

- Prefer native Python exceptions when sufficient.
- Use the Python standard logging library directly when required.
- Introduce interfaces where interchangeable behavior is necessary.
- Prefer simple functions for stateless operations.
- Use object-oriented design where it provides measurable value.
- Create packages and files incrementally.
- Preserve temporal evaluation and data leakage prevention requirements.
- Prioritize working software and automated validation.

## Relationship to Previous Architecture

Previous architecture documents remain available as reference material for potential future versions.

Where previous proposed implementation details conflict with this decision, the Minimum Viable Architecture takes precedence for the MVP.

This decision does not remove the requirements for modularity, dataset independence, predictive reliability, reproducibility, or organizational decision support.
