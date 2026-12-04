# ADR-0006: Use Protocols and Dependency Injection

## Status

Proposed

## Context

The framework requires interchangeable models, metrics, adapters, transformations, and business decision strategies.

High-level coordination must remain independent of concrete implementations.

## Decision

Use typing.Protocol for behavioral abstractions and explicit constructor or function-based dependency injection.

Construct concrete dependencies within an identifiable composition boundary.

## Alternatives Considered

- Direct construction of dependencies inside services.
- Abstract base classes for every interface.
- External dependency injection containers.
- Global service locators.

## Rationale

Structural typing and explicit dependency injection provide flexibility without requiring complex inheritance hierarchies or additional infrastructure.

## Consequences

### Positive

- Reduced coupling.
- Simplified unit testing.
- Replaceable implementations.
- Explicit dependency relationships.

### Negative

- Protocol compatibility requires static analysis and behavioral tests.
- Dependency composition must be maintained.

## Implementation Guidelines

- Prefer small, focused protocols.
- Use abstract base classes only when shared implementation is justified.
- Avoid global mutable service registries.
- Use factories for independently fitted components.
- Keep concrete dependency construction outside orchestration logic.
