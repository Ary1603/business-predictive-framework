# Architecture Decision Records

This directory contains the Architecture Decision Records (ADRs) of the Business Predictive Framework.

ADRs document significant architectural and technical decisions, their context, alternatives, rationale, and consequences.

## Decision Index

| ID                                                | Decision                                     | Status   |
| ------------------------------------------------- | -------------------------------------------- | -------- |
| [0001](0001-adopt-python.md)                      | Adopt Python                                 | Accepted |
| [0002](0002-adopt-uv-and-src-layout.md)           | Adopt uv and src layout                      | Accepted |
| [0003](0003-adopt-modular-monolith.md)            | Adopt a modular monolith                     | Proposed |
| [0004](0004-adopt-oop-and-solid.md)               | Adopt OOP and SOLID principles               | Proposed |
| [0005](0005-use-ports-and-adapters.md)            | Use ports and adapters                       | Proposed |
| [0006](0006-use-protocols-and-di.md)              | Use protocols and dependency injection       | Proposed |
| [0007](0007-use-explicit-data-contracts.md)       | Use explicit data contracts                  | Proposed |
| [0008](0008-configuration-driven-execution.md)    | Configuration-driven execution               | Proposed |
| [0009](0009-use-pipeline-orchestrator.md)         | Use a pipeline orchestrator                  | Proposed |
| [0010](0010-adopt-temporal-evaluation.md)         | Adopt temporal evaluation                    | Proposed |
| [0011](0011-prevent-data-leakage.md)              | Prevent temporal data leakage                | Proposed |
| [0012](0012-compare-predictive-models.md)         | Compare predictive models                    | Proposed |
| [0013](0013-separate-business-decisions.md)       | Separate forecasting from business decisions | Proposed |
| [0014](0014-reproducible-executions.md)           | Ensure reproducible executions               | Proposed |
| [0015](0015-testing-and-quality-gates.md)         | Adopt testing and quality gates              | Accepted |
| [0016](0016-adopt-minimum-viable-architecture.md) | Adopt a Minimum Viable Architecture          | Accepted |

## Decision Lifecycle

- Proposed: Under consideration.
- Accepted: Approved for implementation.
- Rejected: Considered but not approved.
- Superseded: Replaced by another decision.
- Deprecated: No longer recommended or applicable.

## Contribution Guidelines

1. Use template.md when introducing a new decision.
2. Assign the next available sequential identifier.
3. Document the context and alternatives.
4. Explain the rationale and consequences.
5. Review the decision before changing its status to Accepted.
6. Update the decision index.
7. Preserve historical decisions.
8. Reference replacement ADRs when superseding existing decisions.

ADRs must remain consistent with the architecture documentation and implemented framework behavior.
