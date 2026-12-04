# Configuration System Design

## 1. Introduction

### 1.1 Purpose

This document defines the configuration architecture of the Business Predictive Framework, including external configuration formats, validation mechanisms, typed configuration contracts, component registration, configuration lifecycle, and reproducibility requirements.

### 1.2 Objectives

- Enable configuration-driven execution.
- Separate execution parameters from source code.
- Support multiple datasets and predictive experiments.
- Validate configuration before expensive processing.
- Enable interchangeable component implementations.
- Preserve execution reproducibility.
- Prevent unsafe component construction.
- Maintain explicit architectural boundaries.

## 2. Configuration Architecture

The framework will use external configuration files to describe the behavior of individual executions.

Configuration files must describe execution parameters without implementing executable business or predictive logic.

Reusable components must not depend directly on YAML files or unvalidated configuration dictionaries.

The configuration system must remain independent of dataset-specific predictive algorithms.

## 3. Technology Selection

| Technology  | Responsibility                                  | Proposed Status |
| ----------- | ----------------------------------------------- | --------------- |
| YAML        | External execution configuration                | Selected        |
| PyYAML      | YAML parsing                                    | Selected        |
| Pydantic    | Typed configuration and validation              | Selected        |
| Dataclasses | Internal data contracts where appropriate       | Selected        |
| JSON        | Structured metadata and artifact representation | Selected        |
| TOML        | Project and development tooling configuration   | Existing        |
| Hydra       | Advanced configuration management               | Deferred        |

PyYAML and Pydantic are proposed dependencies and must be installed during the corresponding implementation activity.

## 4. Configuration Lifecycle

```mermaid
flowchart TD
    SOURCE[External Configuration]
    LOADER[Configuration Loader]
    RAW[Raw Configuration Mapping]
    VALIDATE[Schema and Semantic Validation]
    CHECK{Configuration Valid?}
    RESOLVE[Resolve Defaults and Paths]
    TYPED[Validated FrameworkConfig]
    COMPOSE[Composition Root]
    EXECUTE[Pipeline Execution]
    ERROR[Configuration Error]

    SOURCE --> LOADER
    LOADER --> RAW
    RAW --> VALIDATE
    VALIDATE --> CHECK
    CHECK -->|Yes| RESOLVE
    CHECK -->|No| ERROR
    RESOLVE --> TYPED
    TYPED --> COMPOSE
    COMPOSE --> EXECUTE
```

Configuration validation must occur before predictive execution.

Default resolution and path normalization may be performed during validation when required by the implementation.

## 5. Configuration Responsibilities

### 5.1 ConfigurationLoader

The configuration loader is responsible for reading external configuration representations and producing raw configuration mappings.

It must not construct predictive models or execute the pipeline.

### 5.2 YamlConfigurationLoader

The YAML loader is responsible for:

- Reading YAML configuration files.
- Parsing configuration through safe loading mechanisms.
- Rejecting malformed documents.
- Rejecting unsupported document structures.
- Detecting duplicate mapping keys.
- Reporting meaningful loading errors.

The YAML loader must not execute arbitrary source code.

### 5.3 Configuration Models

Configuration models represent validated execution parameters.

They must:

- Define explicit field types.
- Declare required and optional parameters.
- Define documented defaults.
- Validate supported values.
- Reject unknown properties.
- Validate cross-field relationships.
- Produce meaningful validation errors.

### 5.4 Composition Root

The composition root consumes validated configuration and constructs concrete framework components.

Configuration models must not be responsible for constructing predictive components.

## 6. Configuration Schema

| Section        | Responsibility                               |
| -------------- | -------------------------------------------- |
| schema_version | Configuration contract version               |
| project        | Experiment identification                    |
| dataset        | Data sources, adapters, schemas, and filters |
| preprocessing  | Validation and transformation configuration  |
| exploration    | Exploratory analysis configuration           |
| features       | Predictive feature configuration             |
| models         | Candidate model configuration                |
| evaluation     | Temporal evaluation and model selection      |
| forecast       | Future forecasting configuration             |
| decision       | Business decision strategy configuration     |
| reporting      | Report and output configuration              |
| execution      | Runtime behavior and persistence             |

Each section should be represented by a focused typed configuration model.

## 7. Root Configuration Contract

The root configuration contract is provisionally named FrameworkConfig.

It aggregates the configuration sections required for a complete framework execution.

```python
class FrameworkConfig(BaseModel):
    schema_version: str
    project: ProjectConfig
    dataset: DatasetConfig
    preprocessing: PreprocessingConfig
    exploration: ExplorationConfig
    features: FeatureConfig
    models: ModelConfig
    evaluation: EvaluationConfig
    forecast: ForecastConfig
    decision: DecisionConfig
    reporting: ReportingConfig
    execution: ExecutionConfig
```

This representation is conceptual and does not establish final implementation signatures.

Configuration models should avoid unexpected mutation after validation. Nested mutable collections must be handled explicitly when immutability is required.

## 8. Project Configuration

**Proposed contract:** ProjectConfig

### Responsibilities

- Identify the project.
- Identify the experiment.
- Provide descriptive experiment metadata.

| Field       | Type   | Required |
| ----------- | ------ | -------- |
| name        | string | Yes      |
| experiment  | string | Yes      |
| description | string | No       |

Project metadata must not contain executable instructions.

## 9. Dataset Configuration

**Proposed contract:** DatasetConfig

### Responsibilities

- Select a supported dataset adapter.
- Define external data sources.
- Define dataset filtering rules.
- Define source and standardized schema information.
- Declare explanatory feature availability.

### Supporting Contracts

- DataSourceConfig.
- DatasetFilterConfig.
- DatasetSchemaConfig.
- FeatureAvailabilityConfig.

### Validation Requirements

- The selected adapter must be registered.
- Required sources must be provided.
- Source formats must be supported.
- Required schema mappings must be present.
- Series identifiers must be unique within the configuration.
- Product limits must be positive when specified.
- Dataset-specific parameters must be validated by the appropriate configuration contract.

### Dataset Independence

Reusable predictive components must not depend on M5-specific configuration fields.

Dataset-specific configuration must remain isolated within the corresponding adapter boundary.

## 10. Preprocessing Configuration

**Proposed contract:** PreprocessingConfig

### Responsibilities

- Configure data quality policies.
- Define ordered transformation operations.
- Configure missing-value handling.
- Configure observation integrity requirements.

### Validation Requirements

- Transformation identifiers must be supported.
- Transformation parameters must be compatible with their implementations.
- Legitimate zero-valued targets must not be interpreted as missing observations.
- Invalid data handling policies must be rejected.
- Stateful transformations must remain subject to temporal fitting restrictions.

Transformation ordering must remain explicit.

## 11. Exploration Configuration

**Proposed contract:** ExplorationConfig

### Responsibilities

- Enable or disable exploratory analysis.
- Select supported analytical operations.
- Define exploration scope.
- Configure visualization generation.

### Temporal Restrictions

Exploration used for predictive development must exclude reserved final evaluation observations.

The initial M5 configuration should use the initial training partition for exploratory activities that influence feature or model development.

Exploratory scope must be recorded in execution metadata.

## 12. Feature Configuration

**Proposed contract:** FeatureConfig

### Responsibilities

- Select feature generators.
- Define lag periods.
- Define rolling window sizes.
- Define calendar attributes.
- Configure explanatory feature usage.

### Validation Requirements

- Feature generator identifiers must be supported.
- Lag periods must be positive.
- Rolling windows must be positive.
- Target-derived rolling features must exclude the current target observation.
- Feature names must not conflict.
- Future explanatory features must satisfy availability requirements.

Feature configuration must remain compatible with both training and forecasting workflows.

## 13. Model Configuration

**Proposed contract:** ModelConfig

### Responsibilities

- Define candidate forecasting models.
- Assign unique candidate identifiers.
- Configure algorithm-specific parameters.
- Configure compatible forecasting strategies.

### Supporting Contract

ModelCandidateConfig represents an individual candidate.

| Field                | Responsibility                                  |
| -------------------- | ----------------------------------------------- |
| id                   | Unique candidate identifier                     |
| type                 | Registered model implementation identifier      |
| parameters           | Algorithm-specific configuration                |
| forecasting_strategy | Compatible multi-step strategy where applicable |

### Validation Requirements

- Candidate identifiers must be unique.
- At least one valid candidate must be configured.
- Model implementation identifiers must be registered.
- Algorithm-specific parameters must be validated.
- Unsupported parameters must be rejected.
- Forecasting strategies must be compatible with the selected models.

Model configuration must not contain arbitrary Python import paths.

## 14. Evaluation Configuration

**Proposed contract:** EvaluationConfig

### Responsibilities

- Define temporal evaluation strategy.
- Configure backtesting windows.
- Configure validation horizons.
- Configure reserved final evaluation.
- Select evaluation metrics.
- Define model selection criteria.

### Proposed Defaults

| Parameter            | Default          |
| -------------------- | ---------------- |
| Backtesting strategy | expanding_window |
| Windows              | 3                |
| Validation horizon   | 28               |
| Window step          | 28               |
| Temporal gap         | 0                |
| Final test horizon   | 28               |
| Primary metric       | mae              |

### Validation Requirements

- Window counts must be positive.
- Evaluation horizons must be positive.
- Temporal gaps must be non-negative.
- The primary metric must belong to the configured metrics.
- The baseline candidate must exist.
- Metric identifiers must be supported.
- Selection policies must be deterministic.

Historical data sufficiency must be validated after ingestion.

## 15. Forecast Configuration

**Proposed contract:** ForecastConfig

### Responsibilities

- Define the future forecast horizon.
- Define the forecast frequency.
- Configure prediction constraints.

| Field                | Proposed Default |
| -------------------- | ---------------- |
| horizon              | 28               |
| frequency            | D                |
| enforce_non_negative | true             |

### Validation Requirements

- The horizon must be positive.
- The frequency must be supported.
- The frequency must be compatible with the dataset.
- Prediction constraints must be compatible with the target domain.

Non-negative prediction constraints are appropriate for the M5 case study but must remain configurable for other forecasting problems.

## 16. Decision Configuration

**Proposed contract:** DecisionConfig

### Responsibilities

- Enable or disable business decision generation.
- Select a registered decision strategy.
- Configure strategy-specific parameters.
- Identify simulated business assumptions.

### Inventory Replenishment Parameters

| Parameter          | Responsibility                     |
| ------------------ | ---------------------------------- |
| simulation         | Identify simulated decision inputs |
| coverage_days      | Forecast coverage period           |
| inventory_position | Simulated inventory position       |
| safety_stock       | Simulated safety stock             |

### Validation Requirements

- Enabled decision strategies must be registered.
- Coverage periods must be positive.
- Coverage periods must not exceed available forecast coverage.
- Safety stock must be non-negative.
- Strategy-specific inventory assumptions must be valid.
- Simulated parameters must be distinguishable from observed values.

Business strategy configuration must not modify predictive model behavior.

## 17. Reporting Configuration

**Proposed contract:** ReportingConfig

### Responsibilities

- Enable or disable optional report generation.
- Select supported report formats.
- Select report sections.
- Configure visualization outputs.

### Proposed Formats

- Markdown.
- JSON.
- CSV.
- PNG for visualizations.

Disabling optional reporting must not prevent mandatory execution metadata and artifact requirements from being satisfied.

## 18. Execution Configuration

**Proposed contract:** ExecutionConfig

### Responsibilities

- Define execution random seeds.
- Define output destinations.
- Configure logging.
- Configure artifact persistence.

### Supporting Contracts

- LoggingConfig.
- PersistenceConfig.

### Validation Requirements

- Logging levels must be supported.
- Output paths must be valid.
- Required artifact policies must remain consistent with execution requirements.
- Random seeds must satisfy the requirements of the selected components.

Execution configuration must not expose sensitive information through logs.

## 19. Configuration Validation Levels

| Level      | Responsibility                                                    |
| ---------- | ----------------------------------------------------------------- |
| Syntax     | Validate the external configuration format                        |
| Schema     | Validate required fields and structure                            |
| Type       | Validate configuration field types                                |
| Constraint | Validate individual parameter values                              |
| Component  | Validate supported implementation identifiers                     |
| Semantic   | Validate relationships between configuration sections             |
| Runtime    | Validate conditions that require loaded data or runtime resources |

Static configuration failures must prevent pipeline execution.

Runtime validation must occur before the affected operation is performed.

## 20. Cross-Field Validation

The configuration system must validate relationships between configuration sections.

Examples include:

- The primary evaluation metric must exist in the metric configuration.
- The configured baseline must exist in the model candidate collection.
- Decision coverage must not exceed forecast coverage.
- Dataset and forecast frequencies must be compatible.
- Forecasting strategies must be compatible with their selected models.
- Enabled components must provide their required parameters.
- Required artifacts must not be disabled by incompatible persistence settings.
- Feature availability policies must be compatible with the forecasting workflow.

Cross-field validation must not require training predictive models.

## 21. Component Registration

The framework will use explicit component registration mechanisms.

Registered identifiers may map to validated configuration contracts and construction functions.

Potential registries include:

- Dataset adapters.
- Data readers.
- Preprocessing transformations.
- Exploratory analyzers.
- Feature generators.
- Forecasting models.
- Evaluation metrics.
- Temporal splitters.
- Decision strategies.
- Report generators.

Registries must reject unsupported identifiers.

Automatic plugin discovery and arbitrary class loading are outside the initial MVP scope.

Registration mechanisms should remain explicit and avoid hidden global mutable state.

## 22. Configuration and Dependency Injection

```mermaid
flowchart TD
    CONFIG[Validated FrameworkConfig]
    ROOT[Composition Root]
    REGISTRY[Component Registries]
    FACTORIES[Component Factories]
    COMPONENTS[Concrete Components]
    PIPELINE[Pipeline Orchestrator]

    CONFIG --> ROOT
    ROOT --> REGISTRY
    REGISTRY --> FACTORIES
    FACTORIES --> COMPONENTS
    COMPONENTS --> PIPELINE
```

The composition root must construct concrete dependencies using validated configuration.

Reusable components should receive only the configuration parameters required for their responsibilities.

Components must not receive the entire FrameworkConfig object unnecessarily.

## 23. Configuration Defaults

Defaults must be explicitly documented and deterministic.

Required business assumptions must not be silently inferred when doing so could produce misleading recommendations.

The initial configuration precedence is:

1. Explicit values in the selected configuration file.
2. Documented configuration model defaults.

Command-line parameter overrides, environment-variable interpolation, and hierarchical configuration inheritance are deferred unless required by the MVP.

The effective configuration must include resolved default values.

## 24. Path Resolution

Relative data and artifact paths must follow a consistent resolution policy.

The proposed MVP policy is to resolve relative paths against the execution working directory.

Example commands should be executed from the project root.

Absolute paths may be supported when valid.

Resolved paths must be recorded where appropriate.

Artifact paths must remain within their configured execution output boundaries.

## 25. Configuration Versioning

Every configuration file must declare a supported schema_version.

Configuration schema versions are independent of the framework package version.

Unsupported schema versions must be rejected explicitly.

Backward-compatible configuration changes should preserve existing execution behavior where practical.

Automatic configuration migration is outside the initial MVP scope.

## 26. Configuration Reproducibility

Every execution should persist an effective configuration snapshot.

The snapshot must include:

- Resolved configuration parameters.
- Applied default values.
- Selected component identifiers.
- Model hyperparameters.
- Evaluation settings.
- Forecast settings.
- Random seeds.
- Business assumptions.
- Configuration schema version.

Sensitive information must be excluded or redacted.

Configuration snapshots must be associated with the corresponding execution identifier.

## 27. Security Considerations

The configuration system must:

- Use safe YAML parsing.
- Reject duplicate configuration keys.
- Reject unsupported component identifiers.
- Reject arbitrary executable expressions.
- Avoid unrestricted dynamic imports.
- Validate configured file paths.
- Avoid logging sensitive values.
- Preserve execution output boundaries.
- Reject unexpected configuration properties.

Configuration files must be treated as external input rather than trusted executable instructions.

## 28. Error Handling

Configuration-related failures must provide meaningful diagnostic information.

Potential error categories include:

- Configuration file not found.
- Unsupported configuration format.
- Invalid configuration syntax.
- Unsupported schema version.
- Missing required configuration field.
- Invalid configuration field type.
- Invalid parameter value.
- Unsupported component identifier.
- Incompatible configuration sections.

External library validation errors may be translated into framework-specific exceptions while preserving relevant diagnostic details.

The final exception hierarchy will be established during core component design.

## 29. Proposed Configuration Files

```text
config/
    m5.yaml
    tabular_example.yaml
```

The M5 configuration will represent the primary forecasting case study.

The tabular example will demonstrate the configuration structure required by a compatible secondary dataset.

The secondary dataset has not yet been selected.

## 30. Testing Strategy

Configuration tests must cover:

- Valid configuration loading.
- Malformed YAML rejection.
- Duplicate mapping key rejection.
- Required field validation.
- Invalid field type rejection.
- Unknown property rejection.
- Default value resolution.
- Cross-field validation.
- Unsupported component identifiers.
- Unsupported schema versions.
- Path resolution.
- Effective configuration serialization.
- Independent component construction.
- Sensitive information handling.

Configuration validation tests should not require training predictive models.

## 31. Acceptance Criteria

The configuration system design is considered acceptable when:

- Framework execution can be described through external configuration.
- Configuration is validated before predictive execution.
- Components are selected through explicit identifiers.
- Dataset-specific configuration remains isolated.
- Configuration defaults are documented.
- Invalid parameter combinations are rejected.
- Model candidates and evaluation settings are configurable.
- Forecast horizons and business strategies are configurable.
- Effective configurations can be persisted.
- Reusable components do not depend directly on YAML representations.
- Configuration-driven execution does not introduce arbitrary code execution.

## 32. Pending Design Decisions

- Final configuration model signatures.
- Component-specific configuration schemas.
- Exact registry implementation.
- Configuration module package structure.
- Configuration exception hierarchy.
- Final feature availability representation.
- Model-specific parameter validation.
- Artifact serialization formats.
- Configuration schema compatibility policy.
- Final secondary dataset configuration.

## 33. Document Status

| Attribute         | Value                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Version           | 0.1.0                                                                                                                  |
| Status            | Proposed                                                                                                               |
| Project phase     | Framework Architecture Design                                                                                          |
| Design activity   | Configuration System                                                                                                   |
| Related documents | high_level_architecture.md, module_design.md, data_contracts.md, interfaces.md, design_patterns.md, pipeline_design.md |
| Next activity     | Package Structure                                                                                                      |

This document establishes the proposed configuration-driven execution architecture of the Business Predictive Framework.
