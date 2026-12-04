# Package Structure and Dependency Design

## 1. Introduction

### 1.1 Purpose

This document defines the proposed physical organization of the Business Predictive Framework, including repository structure, Python package boundaries, module ownership, dependency restrictions, testing organization, and development conventions.

### 1.2 Objectives

- Translate architectural decisions into a maintainable source code structure.
- Preserve separation of responsibilities.
- Establish explicit package boundaries.
- Prevent circular dependencies.
- Support interchangeable implementations.
- Maintain dataset independence.
- Enable incremental implementation.
- Support automated testing and framework extensibility.

## 2. Architectural Organization

The framework will be implemented as a modular monolith organized primarily by functional capabilities.

The package structure incorporates principles from Clean Architecture, Ports and Adapters, object-oriented design, and dependency inversion.

The framework does not require a complete independent architectural layer hierarchy within every functional module.

Additional abstraction layers must be introduced only when justified by concrete requirements.

## 3. Repository Structure

```text
business-predictive-framework/
├── .github/
│   └── workflows/
├── artifacts/
├── config/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
│   ├── architecture/
│   │   └── diagrams/
│   ├── adr/
│   ├── data_dictionary.md
│   ├── data_understanding.md
│   └── mvp_scope.md
├── examples/
├── notebooks/
├── src/
│   └── business_predictive_framework/
├── tests/
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── uv.lock
```

The repository will retain the Python src layout.

Datasets, generated artifacts, and exploratory notebooks must remain separate from the installable framework package.

## 4. Source Package Structure

The following structure represents the proposed target organization of the MVP.

```text
src/
└── business_predictive_framework/
    ├── __init__.py
    │
    ├── core/
    │   ├── __init__.py
    │   ├── exceptions.py
    │   └── logger.py
    │
    ├── application/
    │   ├── __init__.py
    │   ├── pipeline.py
    │   ├── contracts.py
    │   ├── execution.py
    │   ├── composition.py
    │   ├── registry.py
    │   └── facade.py
    │
    ├── configuration/
    │   ├── __init__.py
    │   ├── loader.py
    │   ├── models.py
    │   └── validation.py
    │
    ├── ingestion/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   └── service.py
    │
    ├── preprocessing/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   ├── processor.py
    │   ├── validation.py
    │   └── transformations/
    │       ├── __init__.py
    │       ├── normalization.py
    │       ├── missing_values.py
    │       └── temporal.py
    │
    ├── exploration/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   ├── analyzer.py
    │   ├── statistics.py
    │   └── visualization.py
    │
    ├── features/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   ├── generator.py
    │   └── transformations/
    │       ├── __init__.py
    │       ├── lag.py
    │       ├── rolling.py
    │       └── calendar.py
    │
    ├── modeling/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   ├── forecasting.py
    │   ├── baselines/
    │   │   ├── __init__.py
    │   │   ├── naive.py
    │   │   └── seasonal_naive.py
    │   └── regression/
    │       ├── __init__.py
    │       └── random_forest.py
    │
    ├── evaluation/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   ├── splitters.py
    │   ├── evaluator.py
    │   ├── selection.py
    │   └── metrics/
    │       ├── __init__.py
    │       ├── mae.py
    │       ├── rmse.py
    │       ├── wape.py
    │       └── bias.py
    │
    ├── decision/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   └── strategies/
    │       ├── __init__.py
    │       └── inventory.py
    │
    ├── reporting/
    │   ├── __init__.py
    │   ├── contracts.py
    │   ├── interfaces.py
    │   ├── reporter.py
    │   └── generators/
    │       ├── __init__.py
    │       ├── markdown.py
    │       ├── json.py
    │       └── csv.py
    │
    ├── infrastructure/
    │   ├── __init__.py
    │   ├── readers/
    │   │   ├── __init__.py
    │   │   └── csv_reader.py
    │   ├── adapters/
    │   │   ├── __init__.py
    │   │   ├── m5.py
    │   │   └── tabular.py
    │   └── storage/
    │       ├── __init__.py
    │       └── local.py
    │
    └── cli/
        ├── __init__.py
        └── main.py
```

This structure is an architectural target rather than a requirement to create every file during project initialization.

Files and subpackages must be introduced incrementally as their corresponding responsibilities are implemented.

## 5. Core Package

**Package:** business_predictive_framework.core

### Responsibilities

- Framework-wide exception definitions.
- Shared logging configuration.
- Minimal cross-cutting technical utilities.

### File Responsibilities

| File          | Responsibility                                      |
| ------------- | --------------------------------------------------- |
| exceptions.py | Shared exception hierarchy                          |
| logger.py     | Logging initialization and shared logging utilities |
| **init**.py   | Package initialization and intentional exports      |

### Restrictions

Core must not depend on application, infrastructure, configuration, or functional modules.

Core must not contain dataset-specific behavior, predictive algorithms, or business decision strategies.

Module-specific contracts must remain within their owning modules.

## 6. Application Package

**Package:** business_predictive_framework.application

### Responsibilities

- Pipeline orchestration.
- Execution lifecycle management.
- Dependency composition.
- Component registration.
- Public execution coordination.

### File Responsibilities

| File           | Responsibility                                          |
| -------------- | ------------------------------------------------------- |
| pipeline.py    | Pipeline execution coordination                         |
| contracts.py   | Application-level execution contracts and storage ports |
| execution.py   | Execution context, status, and stage tracking           |
| composition.py | Composition root and dependency construction            |
| registry.py    | Explicit component registration                         |
| facade.py      | Simplified application execution interface              |

The application package must delegate analytical and predictive operations to specialized functional modules.

The composition root may depend on concrete infrastructure implementations.

The pipeline orchestrator must depend on public contracts rather than concrete infrastructure classes.

## 7. Configuration Package

**Package:** business_predictive_framework.configuration

### Responsibilities

- External configuration loading.
- Typed configuration representation.
- Configuration validation.
- Default value resolution.
- Configuration serialization.

### File Responsibilities

| File          | Responsibility                      |
| ------------- | ----------------------------------- |
| loader.py     | Safe external configuration loading |
| models.py     | Typed configuration schemas         |
| validation.py | Semantic and cross-field validation |

Configuration models must not construct predictive components.

Component-specific configuration models may be separated into additional files when their complexity justifies it.

Dataset-specific configuration must remain isolated from reusable predictive behavior.

## 8. Data Ingestion Package

**Package:** business_predictive_framework.ingestion

### Responsibilities

- Define data ingestion contracts.
- Define data adapter and reader interfaces.
- Coordinate dataset ingestion.
- Validate standardized ingestion results.

### File Responsibilities

| File          | Responsibility                       |
| ------------- | ------------------------------------ |
| contracts.py  | Ingestion data and result contracts  |
| interfaces.py | DataAdapter and DataReader protocols |
| service.py    | Ingestion coordination               |

Concrete dataset adapters and external file readers belong to infrastructure.

The ingestion package must not depend directly on M5-specific implementations.

## 9. Data Preprocessing Package

**Package:** business_predictive_framework.preprocessing

### Responsibilities

- Observation integrity validation.
- Data normalization.
- Missing-value handling.
- Deterministic temporal transformations.
- Coordination of preprocessing operations.

### File Responsibilities

| File                              | Responsibility                           |
| --------------------------------- | ---------------------------------------- |
| contracts.py                      | Preprocessing input and result contracts |
| interfaces.py                     | Transformation and validation interfaces |
| processor.py                      | Preprocessing coordination               |
| validation.py                     | Generic data integrity validation        |
| transformations/normalization.py  | Data normalization                       |
| transformations/missing_values.py | Missing-value strategies                 |
| transformations/temporal.py       | Temporal transformations                 |

Stateful preprocessing transformations must respect training partition boundaries.

Dataset-specific integration behavior must remain outside generic preprocessing components.

## 10. Exploratory Data Analysis Package

**Package:** business_predictive_framework.exploration

### Responsibilities

- Descriptive statistical analysis.
- Target distribution analysis.
- Missing-value analysis.
- Temporal pattern exploration.
- Exploratory visualization.

### File Responsibilities

| File             | Responsibility                         |
| ---------------- | -------------------------------------- |
| contracts.py     | Exploration input and result contracts |
| interfaces.py    | Exploratory analysis interfaces        |
| analyzer.py      | Exploration coordination               |
| statistics.py    | Statistical analysis                   |
| visualization.py | Exploratory visualization generation   |

Exploratory components must respect the configured temporal scope.

Exploration must not directly control model selection.

## 11. Feature Engineering Package

**Package:** business_predictive_framework.features

### Responsibilities

- Predictive feature generation.
- Historical lag generation.
- Rolling statistical features.
- Calendar feature generation.
- Feature schema consistency.

### File Responsibilities

| File                        | Responsibility                    |
| --------------------------- | --------------------------------- |
| contracts.py                | Feature data and result contracts |
| interfaces.py               | Feature generation protocols      |
| generator.py                | Feature generation coordination   |
| transformations/lag.py      | Historical lag features           |
| transformations/rolling.py  | Rolling statistical features      |
| transformations/calendar.py | Calendar-based features           |

Feature generation must preserve temporal integrity.

Target-derived features must not access unavailable future observations.

## 12. Predictive Modeling Package

**Package:** business_predictive_framework.modeling

### Responsibilities

- Forecasting model contracts.
- Model training.
- Forecast generation.
- Multi-step forecasting coordination.
- Predictive model metadata.

### File Responsibilities

| File                        | Responsibility                           |
| --------------------------- | ---------------------------------------- |
| contracts.py                | Training and forecasting contracts       |
| interfaces.py               | Forecasting model protocols              |
| forecasting.py              | Multi-step forecasting coordination      |
| baselines/naive.py          | Naive forecasting implementation         |
| baselines/seasonal_naive.py | Seasonal naive implementation            |
| regression/random_forest.py | Random Forest forecasting implementation |

Predictive models must remain independent of concrete dataset adapters, report generators, and business decision strategies.

Model-specific external library usage must remain encapsulated within the corresponding implementation.

The initial modeling package focuses on supervised forecasting.

Additional predictive task families may be introduced in future versions.

## 13. Model Evaluation Package

**Package:** business_predictive_framework.evaluation

### Responsibilities

- Chronological partition generation.
- Predictive experiment coordination.
- Metric calculation.
- Candidate comparison.
- Model selection.
- Reserved final evaluation.

### File Responsibilities

| File            | Responsibility                             |
| --------------- | ------------------------------------------ |
| contracts.py    | Evaluation and comparison contracts        |
| interfaces.py   | Metric, splitter, and selection interfaces |
| splitters.py    | Temporal partition implementations         |
| evaluator.py    | Predictive evaluation coordination         |
| selection.py    | Candidate selection strategies             |
| metrics/mae.py  | Mean Absolute Error                        |
| metrics/rmse.py | Root Mean Squared Error                    |
| metrics/wape.py | Weighted Absolute Percentage Error         |
| metrics/bias.py | Forecast bias                              |

Evaluation components may consume public modeling, preprocessing, and feature engineering contracts.

Predictive modeling components must not depend on evaluation implementations.

Independent fitted state must be preserved between experiments.

## 14. Decision Engine Package

**Package:** business_predictive_framework.decision

### Responsibilities

- Business decision contracts.
- Decision strategy definitions.
- Recommendation generation.
- Business assumption representation.

### File Responsibilities

| File                    | Responsibility                               |
| ----------------------- | -------------------------------------------- |
| contracts.py            | Decision inputs and recommendation contracts |
| interfaces.py           | Decision strategy protocols                  |
| strategies/inventory.py | Simulated inventory replenishment strategy   |

Decision strategies must consume predictive outputs without modifying trained models.

Inventory-specific assumptions must remain isolated within the corresponding decision strategy.

## 15. Reporting Package

**Package:** business_predictive_framework.reporting

### Responsibilities

- Analytical report generation.
- Predictive result presentation.
- Business recommendation presentation.
- Structured report payload generation.

### File Responsibilities

| File                   | Responsibility                               |
| ---------------------- | -------------------------------------------- |
| contracts.py           | Report requests and report payload contracts |
| interfaces.py          | Report generator protocols                   |
| reporter.py            | Reporting coordination                       |
| generators/markdown.py | Markdown report generation                   |
| generators/json.py     | JSON report generation                       |
| generators/csv.py      | Tabular CSV report generation                |

Reporting components must consume existing results rather than unnecessarily recomputing analytical or predictive operations.

Physical artifact persistence must remain behind explicit storage contracts.

## 16. Infrastructure Package

**Package:** business_predictive_framework.infrastructure

### Responsibilities

- External file access.
- Dataset-specific adaptation.
- Local artifact persistence.
- External resource integration.

### Subpackages

| Subpackage | Responsibility                              |
| ---------- | ------------------------------------------- |
| readers    | External data reading implementations       |
| adapters   | Dataset-specific adaptation implementations |
| storage    | Artifact persistence implementations        |

### Dataset Adapters

The M5 adapter will encapsulate:

- M5 source schema interpretation.
- Dataset-specific filtering.
- Wide-to-long conversion.
- Calendar integration.
- Price integration.
- Source relationship validation.

The tabular adapter will support compatible forecasting datasets using configurable source schema mappings.

Infrastructure implementations must satisfy contracts owned by the consuming modules.

## 17. Command-Line Interface Package

**Package:** business_predictive_framework.cli

### Responsibilities

- Parse command-line arguments.
- Validate command invocation.
- Delegate execution to the application facade.
- Present execution summaries.
- Return meaningful process exit codes.

The CLI must not implement predictive or business logic.

The existing package entry point must be updated deliberately when the CLI implementation becomes available.

## 18. Contract Ownership

Contracts must be owned by the module responsible for defining their semantics.

| Contract                           | Owning Package |
| ---------------------------------- | -------------- |
| IngestionResult                    | ingestion      |
| PreprocessingResult                | preprocessing  |
| ExplorationResult                  | exploration    |
| Feature contracts                  | features       |
| Training and forecasting contracts | modeling       |
| EvaluationResult                   | evaluation     |
| ModelComparisonResult              | evaluation     |
| DecisionResult                     | decision       |
| Report payload contracts           | reporting      |
| ExecutionContext                   | application    |
| PipelineResult                     | application    |
| ArtifactStore port                 | application    |
| FrameworkConfig                    | configuration  |

Contract names remain subject to final interface and UML refinement.

Shared contracts must not be relocated into core solely because multiple modules consume them.

## 19. Dependency Rules

### 19.1 General Rules

- Core must not depend on higher-level framework packages.
- Functional modules must not depend on application orchestration.
- Functional modules must not depend on concrete infrastructure implementations.
- Infrastructure must implement contracts owned by consuming modules.
- Application orchestration must depend on public module contracts.
- Concrete dependency construction must occur within the composition boundary.
- Configuration must not depend on predictive implementations.
- CLI must delegate execution to the application boundary.
- Circular imports must be prevented.

### 19.2 Functional Dependencies

The following conceptual dependencies are permitted where required:

- Preprocessing may consume standardized ingestion contracts.
- Exploration may consume standardized or processed data contracts.
- Features may consume eligible historical data contracts.
- Modeling may consume feature contracts.
- Evaluation may consume preprocessing, feature, and modeling contracts.
- Decision may consume forecasting contracts.
- Reporting may consume analytical, predictive, and decision result contracts.

Dependencies must remain directed and must not introduce reverse dependencies.

### 19.3 Dependency Diagram

```mermaid
flowchart TD
    CLI[CLI]
    FACADE[Application Facade]
    COMPOSITION[Composition Root]
    PIPELINE[Pipeline Orchestrator]
    CONFIG[Configuration]
    MODULES[Functional Module Contracts]
    INFRA[Infrastructure Implementations]
    CORE[Core]

    CLI --> FACADE
    FACADE --> COMPOSITION
    FACADE --> PIPELINE

    COMPOSITION --> CONFIG
    COMPOSITION --> PIPELINE
    COMPOSITION --> MODULES
    COMPOSITION --> INFRA

    PIPELINE --> MODULES
    PIPELINE --> CORE

    INFRA --> MODULES
    INFRA --> CORE

    MODULES --> CORE
    CONFIG --> CORE
```

Infrastructure storage implementations may additionally depend on application-owned storage ports.

The application orchestration layer must not import concrete storage implementations.

## 20. Public Package API

The root package should expose a minimal and intentional public interface.

Potential public capabilities include:

- Framework execution.
- Public execution results.
- Selected framework exceptions.
- Documented extension contracts.

Internal implementation classes must not be exported automatically.

Package initialization must avoid expensive operations, dataset loading, model construction, and global runtime side effects.

The existing package entry point must remain functional until its replacement is implemented.

## 21. Testing Structure

```text
tests/
├── unit/
│   ├── core/
│   ├── application/
│   ├── configuration/
│   ├── ingestion/
│   ├── preprocessing/
│   ├── exploration/
│   ├── features/
│   ├── modeling/
│   ├── evaluation/
│   ├── decision/
│   ├── reporting/
│   └── infrastructure/
├── integration/
├── contracts/
├── e2e/
├── fixtures/
│   ├── datasets/
│   └── configurations/
└── conftest.py
```

### 21.1 Unit Tests

Validate individual components using controlled dependencies.

### 21.2 Integration Tests

Validate interactions between concrete framework components.

### 21.3 Contract Tests

Validate interchangeable implementations against common behavioral requirements.

### 21.4 End-to-End Tests

Validate complete configuration-driven framework executions.

### 21.5 Test Fixtures

Fixtures should use small, deterministic datasets and controlled configurations.

Automated tests must not require the complete M5 dataset unless explicitly designated as external dataset validation tests.

## 22. Documentation Structure

```text
docs/
├── architecture/
│   ├── high_level_architecture.md
│   ├── module_design.md
│   ├── data_contracts.md
│   ├── interfaces.md
│   ├── design_patterns.md
│   ├── pipeline_design.md
│   ├── configuration_design.md
│   ├── package_structure.md
│   └── diagrams/
├── adr/
├── data_dictionary.md
├── data_understanding.md
└── mvp_scope.md
```

Architecture documentation must remain consistent with implementation decisions.

Significant architectural changes should be documented through Architecture Decision Records.

## 23. Development Conventions

| Element                 | Convention         |
| ----------------------- | ------------------ |
| Package names           | snake_case         |
| Module names            | snake_case         |
| Class names             | PascalCase         |
| Protocol names          | PascalCase         |
| Functions and methods   | snake_case         |
| Constants               | UPPER_SNAKE_CASE   |
| Internal attributes     | Leading underscore |
| Exception classes       | Error suffix       |
| Test modules            | test\_ prefix      |
| Comments and docstrings | English            |

Type annotations must be provided for public interfaces.

Existing Ruff, mypy, pytest, and uv configurations must remain part of the development workflow.

## 24. Import Guidelines

- Prefer explicit absolute imports across package boundaries.
- Avoid wildcard imports.
- Avoid importing internal implementation details unnecessarily.
- Keep package initialization lightweight.
- Use explicit public contracts for cross-module communication.
- Resolve circular dependency causes rather than hiding them through arbitrary local imports.
- Use type-checking-only imports when appropriate and when they do not conceal architectural dependency violations.

## 25. Incremental Implementation

The target package structure must be implemented progressively.

| Implementation Stage       | Primary Packages          |
| -------------------------- | ------------------------- |
| Core foundation            | core                      |
| Configuration foundation   | configuration             |
| Data ingestion             | ingestion, infrastructure |
| Data preprocessing         | preprocessing             |
| Exploratory analysis       | exploration               |
| Feature engineering        | features                  |
| Predictive modeling        | modeling                  |
| Model evaluation           | evaluation                |
| Business decisions         | decision                  |
| Reporting and persistence  | reporting, infrastructure |
| Pipeline integration       | application               |
| Public execution interface | cli, application          |

Application contracts and minimal composition mechanisms may be introduced earlier when required by a concrete implementation.

Empty placeholder modules should not be created solely to reproduce the complete target directory structure.

## 26. Architectural Risks

| Risk                         | Mitigation                                          |
| ---------------------------- | --------------------------------------------------- |
| Circular dependencies        | Explicit dependency rules and ownership boundaries  |
| Oversized core package       | Restrict core to shared technical capabilities      |
| Excessive file fragmentation | Introduce files when responsibilities justify them  |
| Dataset-specific coupling    | Isolate external schemas in adapters                |
| Oversized application layer  | Delegate specialized behavior                       |
| Premature abstraction        | Implement contracts alongside concrete requirements |
| Unstable public API          | Maintain intentional exports                        |
| Expensive automated tests    | Use small deterministic fixtures                    |

## 27. Acceptance Criteria

The package structure is considered acceptable when:

- The installable package uses the src layout.
- Functional capabilities have explicit ownership boundaries.
- Dataset-specific implementations remain isolated.
- Public contracts belong to their owning modules.
- Dependency rules are documented.
- Circular dependencies are avoided.
- The composition root is identifiable.
- Testing organization reflects framework capabilities.
- Public execution interfaces remain independent of analytical implementation details.
- The structure supports incremental implementation.
- Existing development tooling remains compatible.

## 28. Pending Design Decisions

- Final class names and method signatures.
- Detailed UML relationships.
- Final configuration model organization.
- Component registration implementation.
- Artifact storage contract signatures.
- Multi-step forecasting component ownership.
- Public package export policy.
- Automated architecture dependency checks.
- Final secondary dataset adapter requirements.

## 29. Document Status

| Attribute       | Value                         |
| --------------- | ----------------------------- |
| Version         | 0.1.0                         |
| Status          | Proposed                      |
| Project phase   | Framework Architecture Design |
| Design activity | Package Structure             |
| Next activity   | UML Class Diagrams            |

This document establishes the proposed physical package organization and dependency boundaries of the Business Predictive Framework.
