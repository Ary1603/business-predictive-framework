# UML Class Design

## 1. Introduction

### 1.1 Purpose

This document defines the proposed object-oriented class architecture of the Business Predictive Framework.

It establishes the principal classes, interfaces, responsibilities, relationships, dependency boundaries, and collaboration mechanisms required to implement the MVP.

### 1.2 Objectives

- Translate architectural responsibilities into object-oriented components.
- Establish explicit interface and implementation relationships.
- Support interchangeable predictive components.
- Preserve dataset independence.
- Apply SOLID principles.
- Prevent circular dependencies.
- Support incremental implementation and automated testing.
- Maintain traceability between architectural design and source code.

## 2. Modeling Conventions

The framework uses UML class diagrams to represent its proposed static structure.

| Relationship | Meaning                                            |
| ------------ | -------------------------------------------------- |
| Inheritance  | Specialization of an existing class                |
| Realization  | Implementation of an interface or protocol         |
| Composition  | Ownership with controlled component lifecycle      |
| Aggregation  | Association with independently existing components |
| Association  | Structural relationship between components         |
| Dependency   | Usage of another component or contract             |

Python protocols will be preferred for interchangeable behavioral contracts.

Composition and dependency injection will be preferred over unnecessary implementation inheritance.

The diagrams represent conceptual interfaces rather than finalized Python signatures.

## 3. Diagram Inventory

| Identifier | Diagram                   | Primary Package           |
| ---------- | ------------------------- | ------------------------- |
| UML-001    | Application Architecture  | application               |
| UML-002    | Core Components           | core                      |
| UML-003    | Configuration System      | configuration             |
| UML-004    | Data Ingestion            | ingestion, infrastructure |
| UML-005    | Data Preprocessing        | preprocessing             |
| UML-006    | Exploratory Data Analysis | exploration               |
| UML-007    | Feature Engineering       | features                  |
| UML-008    | Predictive Modeling       | modeling                  |
| UML-009    | Model Evaluation          | evaluation                |
| UML-010    | Decision and Reporting    | decision, reporting       |

## 4. UML-001 — Application Architecture

```mermaid
classDiagram
    class FrameworkFacade {
        +run(config_path) PipelineResult
    }

    class CompositionRoot {
        +build(config) PipelineOrchestrator
    }

    class ComponentRegistry {
        -factories
        +register(identifier, factory)
        +resolve(identifier)
    }

    class PipelineOrchestrator {
        +run(context) PipelineResult
    }

    class ExecutionContext {
        +run_id
        +started_at
        +random_seed
        +output_directory
    }

    class PipelineResult {
        +run_id
        +status
        +forecast
        +evaluation
        +decisions
        +artifacts
    }

    class ArtifactStore {
        <<interface>>
        +save(artifact) ArtifactReference
    }

    FrameworkFacade --> CompositionRoot
    FrameworkFacade --> PipelineOrchestrator
    CompositionRoot --> ComponentRegistry
    CompositionRoot ..> PipelineOrchestrator
    PipelineOrchestrator --> ArtifactStore
    PipelineOrchestrator ..> ExecutionContext
    PipelineOrchestrator ..> PipelineResult
```

### Design Rules

- The facade exposes a simplified execution interface.
- The composition root constructs concrete dependencies.
- The registry resolves explicitly registered component identifiers.
- The pipeline orchestrator coordinates specialized components.
- The pipeline must not implement predictive algorithms.
- Artifact persistence must remain behind a storage contract.
- Execution results must preserve run-level traceability.

## 5. UML-002 — Core Components

```mermaid
classDiagram
    class Exception
    class FrameworkError
    class ConfigurationError
    class DataIngestionError
    class DataValidationError
    class PreprocessingError
    class FeatureEngineeringError
    class ModelTrainingError
    class ForecastingError
    class EvaluationError
    class DecisionError
    class ArtifactError

    Exception <|-- FrameworkError
    FrameworkError <|-- ConfigurationError
    FrameworkError <|-- DataIngestionError
    FrameworkError <|-- DataValidationError
    FrameworkError <|-- PreprocessingError
    FrameworkError <|-- FeatureEngineeringError
    FrameworkError <|-- ModelTrainingError
    FrameworkError <|-- ForecastingError
    FrameworkError <|-- EvaluationError
    FrameworkError <|-- DecisionError
    FrameworkError <|-- ArtifactError
```

### Logging Design

The framework will initially use the Python standard logging library.

The core logging module will provide functions for logging configuration and named logger retrieval.

Potential operations include:

- configure_logging
- get_logger

A custom logging class is not required unless justified by additional behavior.

### Design Rules

- Core must remain independent of higher-level packages.
- Framework exceptions must preserve relevant diagnostic context.
- External exceptions may be translated at appropriate module boundaries.
- Logging configuration must occur explicitly.
- Importing the package must not create global runtime side effects.

## 6. UML-003 — Configuration System

```mermaid
classDiagram
    class ConfigurationLoader {
        <<interface>>
        +load(path) Mapping
    }

    class YamlConfigurationLoader {
        +load(path) Mapping
    }

    class ConfigurationValidator {
        +validate(raw_config) FrameworkConfig
    }

    class FrameworkConfig
    class ProjectConfig
    class DatasetConfig
    class PreprocessingConfig
    class ExplorationConfig
    class FeatureConfig
    class ModelConfig
    class EvaluationConfig
    class ForecastConfig
    class DecisionConfig
    class ReportingConfig
    class ExecutionConfig

    ConfigurationLoader <|.. YamlConfigurationLoader
    ConfigurationValidator ..> FrameworkConfig

    FrameworkConfig *-- ProjectConfig
    FrameworkConfig *-- DatasetConfig
    FrameworkConfig *-- PreprocessingConfig
    FrameworkConfig *-- ExplorationConfig
    FrameworkConfig *-- FeatureConfig
    FrameworkConfig *-- ModelConfig
    FrameworkConfig *-- EvaluationConfig
    FrameworkConfig *-- ForecastConfig
    FrameworkConfig *-- DecisionConfig
    FrameworkConfig *-- ReportingConfig
    FrameworkConfig *-- ExecutionConfig
```

### Design Rules

- External configuration must be validated before execution.
- Configuration loading must remain independent of component construction.
- Configuration models must represent typed execution parameters.
- Components must receive only their required configuration.
- Unsupported identifiers and incompatible parameters must be rejected.
- Configuration must not contain arbitrary executable code.

## 7. UML-004 — Data Ingestion

```mermaid
classDiagram
    class DataReader {
        <<interface>>
        +read(source) DataFrame
    }

    class CsvDataReader
    class DataAdapter {
        <<interface>>
        +load(config) IngestionResult
    }

    class M5DataAdapter
    class TabularDataAdapter

    class IngestionService {
        -adapter
        +ingest(config) IngestionResult
    }

    class IngestionResult {
        +dataset
        +source_metadata
        +quality_summary
    }

    class Dataset {
        +observations
        +schema
        +metadata
    }

    DataReader <|.. CsvDataReader
    DataAdapter <|.. M5DataAdapter
    DataAdapter <|.. TabularDataAdapter
    M5DataAdapter --> DataReader
    TabularDataAdapter --> DataReader
    IngestionService --> DataAdapter
    IngestionService ..> IngestionResult
    IngestionResult *-- Dataset
```

### Design Rules

- DataReader defines external data access behavior.
- DataAdapter defines standardized dataset adaptation behavior.
- Dataset-specific transformations belong to concrete adapters.
- IngestionService coordinates ingestion through abstractions.
- Standardized datasets must preserve schema and source metadata.
- Reusable predictive modules must remain independent of M5-specific classes.

## 8. UML-005 — Data Preprocessing

```mermaid
classDiagram
    class DataPreprocessor {
        +process(dataset) PreprocessingResult
    }

    class DataValidator {
        <<interface>>
        +validate(dataset) DataQualityResult
    }

    class DatasetValidator

    class DataTransformation {
        <<interface>>
        +transform(dataset) Dataset
    }

    class DataTypeNormalizer
    class MissingValueHandler
    class TemporalSorter

    class PreprocessingResult {
        +dataset
        +quality_result
        +applied_transformations
    }

    DataValidator <|.. DatasetValidator
    DataTransformation <|.. DataTypeNormalizer
    DataTransformation <|.. MissingValueHandler
    DataTransformation <|.. TemporalSorter

    DataPreprocessor --> DataValidator
    DataPreprocessor o-- DataTransformation
    DataPreprocessor ..> PreprocessingResult
```

### Design Rules

- Transformations must remain independently testable.
- Transformation ordering must be explicit.
- Valid zero-valued targets must be preserved.
- Invalid observations must be handled according to configured policies.
- Stateful transformations require a separate fitting contract.
- Stateful transformations must be fitted exclusively on eligible training observations.

## 9. UML-006 — Exploratory Data Analysis

```mermaid
classDiagram
    class ExploratoryAnalyzer {
        +analyze(dataset) ExplorationResult
    }

    class StatisticalAnalysis {
        <<interface>>
        +analyze(dataset) AnalysisResult
    }

    class DescriptiveStatistics
    class MissingValueAnalysis
    class TargetDistributionAnalysis
    class TemporalTrendAnalysis

    class VisualizationGenerator {
        <<interface>>
        +generate(dataset) VisualizationResult
    }

    class DistributionVisualizer
    class TimeSeriesVisualizer
    class ExplorationResult

    StatisticalAnalysis <|.. DescriptiveStatistics
    StatisticalAnalysis <|.. MissingValueAnalysis
    StatisticalAnalysis <|.. TargetDistributionAnalysis
    StatisticalAnalysis <|.. TemporalTrendAnalysis

    VisualizationGenerator <|.. DistributionVisualizer
    VisualizationGenerator <|.. TimeSeriesVisualizer

    ExploratoryAnalyzer o-- StatisticalAnalysis
    ExploratoryAnalyzer o-- VisualizationGenerator
    ExploratoryAnalyzer ..> ExplorationResult
```

### Design Rules

- Statistical analyses must remain independently executable.
- Visualization generation must remain separate from predictive training.
- Exploration must respect the configured temporal scope.
- Reserved final evaluation observations must not influence model development.

## 10. UML-007 — Feature Engineering

```mermaid
classDiagram
    class FeatureEngineeringService {
        +fit(training_data)
        +transform(data) FeatureDataset
    }

    class FeatureTransformation {
        <<interface>>
        +fit(training_data)
        +transform(data) FeatureDataset
    }

    class LagFeatureGenerator
    class RollingFeatureGenerator
    class CalendarFeatureGenerator

    class FeatureDataset {
        +observations
        +feature_columns
        +target_column
        +metadata
    }

    FeatureTransformation <|.. LagFeatureGenerator
    FeatureTransformation <|.. RollingFeatureGenerator
    FeatureTransformation <|.. CalendarFeatureGenerator

    FeatureEngineeringService o-- FeatureTransformation
    FeatureEngineeringService ..> FeatureDataset
```

### Design Rules

- Feature transformations must preserve temporal integrity.
- Lag and rolling features must be calculated within individual time series.
- Target-derived rolling features must exclude the current observation.
- Training and inference feature schemas must remain compatible.
- Future explanatory variables must satisfy availability requirements.
- Stateless transformations may implement fit as a no-op when a common interface is required.
- Multi-step forecasting must not consume unavailable future target observations.

## 11. UML-008 — Predictive Modeling

```mermaid
classDiagram
    class ForecastingModel {
        <<interface>>
        +fit(training_data)
        +predict(request) ForecastResult
        +get_metadata() ModelMetadata
    }

    class NaiveForecastingModel
    class SeasonalNaiveModel
    class RandomForestForecastingModel

    class ForecastingService {
        +train(training_data)
        +forecast(request) ForecastResult
    }

    class ForecastRequest {
        +forecast_origin
        +horizon
        +frequency
        +future_covariates
    }

    class ForecastResult {
        +predictions
        +model_id
        +forecast_origin
        +horizon
    }

    ForecastingModel <|.. NaiveForecastingModel
    ForecastingModel <|.. SeasonalNaiveModel
    ForecastingModel <|.. RandomForestForecastingModel

    ForecastingService --> ForecastingModel
    ForecastingService ..> ForecastRequest
    ForecastingService ..> ForecastResult
```

### Design Rules

- Forecasting models must satisfy common behavioral contracts.
- Concrete models must encapsulate algorithm-specific implementation details.
- Model instances must maintain independent fitted state.
- Models must not depend on concrete dataset adapters.
- Forecast results must preserve model identity and temporal metadata.
- Recursive forecasting must use only eligible historical observations, available covariates, and previously generated predictions.
- Multi-step forecasting coordination must avoid circular dependencies between modeling and feature engineering.

## 12. UML-009 — Model Evaluation

```mermaid
classDiagram
    class ModelEvaluator {
        +evaluate(dataset, candidates) EvaluationResult
    }

    class TemporalSplitter {
        <<interface>>
        +split(dataset) TemporalFoldCollection
    }

    class ExpandingWindowSplitter

    class EvaluationMetric {
        <<interface>>
        +calculate(actual, predicted) MetricResult
    }

    class MAEMetric
    class RMSEMetric
    class WAPEMetric
    class ForecastBiasMetric

    class ModelFactory {
        <<interface>>
        +create(candidate) ForecastingModel
    }

    class FeaturePipelineFactory {
        <<interface>>
        +create() FeatureEngineeringService
    }

    class ModelSelector {
        +select(results) ModelSelectionResult
    }

    class EvaluationResult {
        +fold_results
        +aggregated_metrics
        +candidate_results
    }

    TemporalSplitter <|.. ExpandingWindowSplitter

    EvaluationMetric <|.. MAEMetric
    EvaluationMetric <|.. RMSEMetric
    EvaluationMetric <|.. WAPEMetric
    EvaluationMetric <|.. ForecastBiasMetric

    ModelEvaluator --> TemporalSplitter
    ModelEvaluator o-- EvaluationMetric
    ModelEvaluator --> ModelFactory
    ModelEvaluator --> FeaturePipelineFactory
    ModelEvaluator ..> EvaluationResult
    ModelSelector ..> EvaluationResult
```

### Design Rules

- Evaluation must use chronological partitions.
- Each candidate and fold must use independent fitted model state.
- Stateful preprocessing and feature transformations must be fitted within the corresponding training partition.
- Metrics must consume aligned actual and predicted observations.
- Undefined metric values must be represented explicitly.
- Model selection must follow deterministic criteria.
- Reserved final evaluation observations must not influence candidate selection.
- Final evaluation must be recorded before refitting the selected model for future forecasting.

## 13. UML-010 — Decision Engine and Reporting

```mermaid
classDiagram
    class DecisionStrategy {
        <<interface>>
        +recommend(request) DecisionResult
    }

    class InventoryReplenishmentStrategy

    class DecisionEngine {
        +execute(request) DecisionResult
    }

    class DecisionRequest {
        +forecast
        +business_context
    }

    class DecisionResult {
        +recommendations
        +assumptions
        +is_simulated
    }

    class ReportGenerator {
        <<interface>>
        +generate(request) ReportPayload
    }

    class MarkdownReportGenerator
    class JsonReportGenerator
    class CsvReportGenerator

    class ReportingService {
        +generate(request) ReportCollection
    }

    DecisionStrategy <|.. InventoryReplenishmentStrategy
    DecisionEngine --> DecisionStrategy
    DecisionEngine ..> DecisionRequest
    DecisionEngine ..> DecisionResult

    ReportGenerator <|.. MarkdownReportGenerator
    ReportGenerator <|.. JsonReportGenerator
    ReportGenerator <|.. CsvReportGenerator

    ReportingService o-- ReportGenerator
    ReportingService ..> DecisionResult
```

### Design Rules

- Decision strategies must consume existing predictive results.
- Business decision logic must remain independent of predictive model training.
- Simulated assumptions must be explicitly represented.
- Inventory recommendations must not be presented as validated operational decisions.
- Report generators must consume existing analytical and predictive results.
- Report generation must remain separate from physical artifact persistence.

## 14. Cross-Module Collaboration

```mermaid
flowchart TD
    FACADE[FrameworkFacade]
    ROOT[CompositionRoot]
    PIPELINE[PipelineOrchestrator]
    INGESTION[IngestionService]
    PREPROCESSOR[DataPreprocessor]
    EDA[ExploratoryAnalyzer]
    EVALUATOR[ModelEvaluator]
    FEATURES[FeatureEngineeringService]
    MODEL[ForecastingModel]
    SELECTOR[ModelSelector]
    FORECAST[ForecastingService]
    DECISION[DecisionEngine]
    REPORT[ReportingService]
    STORAGE[ArtifactStore]

    FACADE --> ROOT
    ROOT --> PIPELINE
    PIPELINE --> INGESTION
    PIPELINE --> PREPROCESSOR
    PIPELINE --> EDA
    PIPELINE --> EVALUATOR
    PIPELINE --> SELECTOR
    PIPELINE --> FORECAST
    PIPELINE --> DECISION
    PIPELINE --> REPORT
    PIPELINE --> STORAGE

    EVALUATOR --> FEATURES
    EVALUATOR --> MODEL
    FORECAST --> FEATURES
    FORECAST --> MODEL
```

This diagram represents conceptual collaboration rather than execution order or unrestricted import permissions.

Temporal evaluation coordinates repeated training and forecasting experiments through appropriate factories and public contracts.

## 15. Class Ownership

| Class or Contract         | Owning Package |
| ------------------------- | -------------- |
| FrameworkError            | core           |
| FrameworkFacade           | application    |
| CompositionRoot           | application    |
| ComponentRegistry         | application    |
| PipelineOrchestrator      | application    |
| ExecutionContext          | application    |
| PipelineResult            | application    |
| ArtifactStore             | application    |
| FrameworkConfig           | configuration  |
| ConfigurationLoader       | configuration  |
| YamlConfigurationLoader   | configuration  |
| Dataset                   | ingestion      |
| DataReader                | ingestion      |
| DataAdapter               | ingestion      |
| IngestionService          | ingestion      |
| CsvDataReader             | infrastructure |
| M5DataAdapter             | infrastructure |
| TabularDataAdapter        | infrastructure |
| DataPreprocessor          | preprocessing  |
| DataTransformation        | preprocessing  |
| ExploratoryAnalyzer       | exploration    |
| FeatureEngineeringService | features       |
| ForecastingModel          | modeling       |
| ForecastingService        | modeling       |
| ModelEvaluator            | evaluation     |
| ModelFactory              | evaluation     |
| FeaturePipelineFactory    | evaluation     |
| TemporalSplitter          | evaluation     |
| EvaluationMetric          | evaluation     |
| ModelSelector             | evaluation     |
| DecisionEngine            | decision       |
| DecisionStrategy          | decision       |
| ReportingService          | reporting      |
| ReportGenerator           | reporting      |

Contracts must remain within the modules responsible for defining their semantics.

Concrete construction functions may be implemented within the application composition boundary.

## 16. SOLID Principles

### Single Responsibility Principle

Classes must maintain focused responsibilities and delegate unrelated operations.

### Open/Closed Principle

New compatible adapters, transformations, models, metrics, and decision strategies should be introduced without unnecessary modifications to orchestration logic.

### Liskov Substitution Principle

Implementations must preserve the behavioral guarantees of their corresponding interfaces.

### Interface Segregation Principle

Interfaces must remain focused on the requirements of their consumers.

### Dependency Inversion Principle

High-level coordination must depend on abstractions rather than concrete external implementations.

## 17. Design Pattern Traceability

| Pattern              | Representative Components                            |
| -------------------- | ---------------------------------------------------- |
| Strategy             | ForecastingModel, DecisionStrategy, EvaluationMetric |
| Adapter              | M5DataAdapter, TabularDataAdapter                    |
| Factory              | ModelFactory, FeaturePipelineFactory                 |
| Facade               | FrameworkFacade                                      |
| Pipeline             | PipelineOrchestrator                                 |
| Dependency Injection | CompositionRoot                                      |
| Registry             | ComponentRegistry                                    |

Patterns must be introduced only when they address concrete design requirements.

## 18. Object Lifecycle Management

- Validated configuration is constructed before predictive execution.
- Dependencies are composed explicitly.
- Execution context is created independently for each run.
- Model instances must not share mutable fitted state between candidates or folds.
- Stateful preprocessing and feature transformations must be recreated or reset appropriately.
- Artifact storage must remain associated with the corresponding execution.
- Global mutable component registries should be avoided.
- Dataset ownership and mutation policies must be explicit.

## 19. Testing Implications

The proposed class architecture must support:

- Unit testing with injected dependencies.
- Contract testing of interchangeable implementations.
- Independent metric verification.
- Temporal leakage prevention tests.
- Model state isolation tests.
- Adapter integration tests.
- Configuration validation tests.
- Pipeline integration tests.
- End-to-end execution tests.

Tests should use small deterministic datasets whenever possible.

## 20. Incremental Implementation

The class architecture represents the proposed target structure of the MVP.

Classes must be implemented progressively according to the project roadmap.

The initial implementation will focus on core exceptions and logging.

Subsequent implementation activities will introduce configuration, ingestion, preprocessing, exploration, feature engineering, modeling, evaluation, decisions, reporting, and application integration.

Empty classes must not be introduced solely to reproduce the UML diagrams.

## 21. Acceptance Criteria

The UML design is considered acceptable when:

- Principal class responsibilities are documented.
- Interface and implementation relationships are identifiable.
- Dataset-specific behavior remains isolated.
- Dependency inversion is represented.
- Predictive components support interchangeable implementations.
- Model and transformation state isolation is established.
- Temporal evaluation boundaries are represented.
- Class ownership is consistent with package boundaries.
- Business decisions remain independent of model training.
- The design supports incremental implementation.

## 22. Pending Design Decisions

- Final Python method signatures.
- Final dataclass and protocol definitions.
- Dataset mutation and ownership policies.
- Exact fitted transformation lifecycle.
- Multi-step forecasting coordination details.
- Model and feature factory implementations.
- Metric aggregation policies.
- Artifact serialization contracts.
- Public API export policy.
- Secondary dataset requirements.

These decisions must be refined during the corresponding implementation activities.

## 23. Document Status

| Attribute       | Value                         |
| --------------- | ----------------------------- |
| Version         | 0.1.0                         |
| Status          | Proposed                      |
| Project phase   | Framework Architecture Design |
| Design activity | UML Class Diagrams            |
| Next activity   | Architecture Decision Records |

This document establishes the proposed object-oriented class architecture of the Business Predictive Framework.
