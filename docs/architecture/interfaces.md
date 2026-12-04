# Interfaces and Abstractions

## 1. Introduction

### 1.1 Purpose

This document defines the proposed behavioral contracts and abstraction mechanisms of the Business Predictive Framework.

These contracts establish how components collaborate while remaining independent of concrete implementations.

### 1.2 Objectives

- Reduce coupling between modules.
- Enable interchangeable component implementations.
- Apply dependency inversion.
- Support independent component testing.
- Promote dataset independence.
- Enable extensibility through composition.
- Preserve behavioral consistency.
- Prevent unnecessary inheritance hierarchies.
- Maintain temporal integrity.

## 2. Abstraction Strategy

### 2.1 Protocol-Based Interfaces

Python Protocol will be the preferred mechanism for defining public behavioral interfaces.

Protocols provide structural subtyping and allow compatible implementations without mandatory explicit inheritance.

Public protocols must expose only the capabilities required by their consumers.

### 2.2 Abstract Base Classes

Abstract base classes may be introduced when components require:

- Shared implementation behavior.
- Common lifecycle management.
- Reusable internal validation.
- Explicit inheritance-based extension mechanisms.

Abstract base classes must not be introduced solely to establish a one-to-one relationship with concrete implementations.

### 2.3 Composition

Component behavior should preferably be assembled through composition.

Concrete dependencies must be supplied explicitly through constructors or method parameters.

### 2.4 Functional Utilities

Stateless operations may be implemented as functions when behavioral abstraction or state encapsulation is unnecessary.

Object-oriented programming must not introduce unnecessary complexity.

## 3. Interface Design Principles

Every behavioral interface should:

- Represent a clearly defined capability.
- Have an identifiable owning module.
- Expose explicit parameter and return types.
- Define behavioral expectations.
- Document relevant preconditions and postconditions.
- Avoid unnecessary methods.
- Remain independent of dataset-specific implementations.
- Support independent testing.
- Avoid hidden mutable dependencies.

Interfaces must not be considered valid solely because their method signatures are compatible.

Implementations must also satisfy their semantic and behavioral requirements.

## 4. Interface Inventory

| ID     | Interface              | Owner                     |
| ------ | ---------------------- | ------------------------- |
| IF-001 | DataReader             | Data Ingestion            |
| IF-002 | DataAdapter            | Data Ingestion            |
| IF-003 | DataValidator          | Data Preprocessing        |
| IF-004 | DataTransformer        | Data Preprocessing        |
| IF-005 | FittableTransformer    | Data Preprocessing        |
| IF-006 | ExploratoryAnalyzer    | Exploratory Data Analysis |
| IF-007 | FeatureGenerator       | Feature Engineering       |
| IF-008 | ForecastingModel       | Predictive Modeling       |
| IF-009 | ModelFactory           | Predictive Modeling       |
| IF-010 | EvaluationMetric       | Model Evaluation          |
| IF-011 | TemporalSplitter       | Model Evaluation          |
| IF-012 | ModelEvaluator         | Model Evaluation          |
| IF-013 | ModelSelectionStrategy | Model Evaluation          |
| IF-014 | DecisionStrategy       | Decision Engine           |
| IF-015 | ReportGenerator        | Reporting                 |
| IF-016 | ConfigurationLoader    | Configuration             |
| IF-017 | ArtifactStore          | Application               |
| IF-018 | ModelRepository        | Predictive Modeling       |

The inventory represents proposed extension points.

Interfaces should be implemented incrementally when required by concrete framework capabilities.

## 5. DataReader

**Interface ID:** IF-001

**Owner:** Data Ingestion

### Purpose

Provide a consistent abstraction for loading tabular data from external resources.

### Proposed Signature

```python
class DataReader(Protocol):

    def read(
        self,
        source: DataSource,
    ) -> pd.DataFrame:
        ...
```

### Preconditions

- The source reference must be valid.
- The source format must be supported.
- Required access permissions must be available.

### Postconditions

- A tabular representation is returned.
- The source resource remains unmodified.
- Loading failures are communicated through appropriate exceptions.

### Potential Implementations

- CsvDataReader.
- ParquetDataReader.
- ExcelDataReader.

Only CSV loading is required by the initial MVP.

## 6. DataAdapter

**Interface ID:** IF-002

**Owner:** Data Ingestion

### Purpose

Convert dataset-specific structures into standardized framework representations.

### Proposed Signature

```python
class DataAdapter(Protocol):

    def load(self) -> IngestionResult:
        ...
```

### Behavioral Requirements

- Validate required source schemas.
- Encapsulate dataset-specific transformations.
- Validate source relationships.
- Produce standardized dataset representations.
- Preserve relevant provenance information.
- Report ingestion warnings.

### Potential Implementations

- M5DataAdapter.
- TabularDataAdapter.

Concrete adapters may receive data readers and validated adapter configuration through dependency injection.

## 7. DataValidator

**Interface ID:** IF-003

**Owner:** Data Preprocessing

### Purpose

Evaluate dataset integrity against defined validation rules.

### Proposed Signature

```python
class DataValidator(Protocol):

    def validate(
        self,
        dataset: Dataset,
    ) -> DataQualityResult:
        ...
```

### Behavioral Requirements

- Validation must not unexpectedly mutate the input dataset.
- Validation findings must distinguish warnings from critical failures.
- Legitimate zero-valued observations must not be treated as missing values.
- Validation rules must be identifiable.

### Potential Implementations

- SchemaValidator.
- ObservationValidator.
- TemporalIntegrityValidator.

## 8. DataTransformer

**Interface ID:** IF-004

**Owner:** Data Preprocessing

### Purpose

Represent a configurable data transformation operation.

### Proposed Signature

```python
class DataTransformer(Protocol):

    def transform(
        self,
        dataset: Dataset,
    ) -> Dataset:
        ...
```

### Behavioral Requirements

- Input ownership rules must be respected.
- Transformation behavior must be documented.
- Resulting metadata must remain consistent.
- Temporal integrity must be preserved.
- Unexpected input mutation must be avoided.

### Potential Implementations

- TemporalSorter.
- DuplicateRemover.
- DataTypeNormalizer.

## 9. FittableTransformer

**Interface ID:** IF-005

**Owner:** Data Preprocessing

### Purpose

Represent transformations that learn parameters from eligible training observations.

### Proposed Signature

```python
class FittableTransformer(DataTransformer, Protocol):

    def fit(
        self,
        dataset: Dataset,
    ) -> None:
        ...
```

### Behavioral Requirements

- Fitting must use eligible training observations only.
- Learned parameters must be retained consistently.
- Transformation must not silently refit learned parameters.
- Invalid lifecycle operations must produce meaningful errors.
- Each evaluation window must use isolated fitted state.

### Potential Implementations

- MeanImputer.
- MedianImputer.
- StandardizationTransformer.

The implementation of these transformations must be justified by the selected forecasting workflow.

## 10. ExploratoryAnalyzer

**Interface ID:** IF-006

**Owner:** Exploratory Data Analysis

### Purpose

Generate descriptive analytical findings from eligible datasets.

### Proposed Signature

```python
class ExploratoryAnalyzer(Protocol):

    def analyze(
        self,
        dataset: Dataset,
    ) -> ExplorationResult:
        ...
```

### Behavioral Requirements

- Input datasets must remain unmodified.
- Analysis scope must be identifiable.
- Results must describe their associated variables and groups.
- Modeling-related exploration must respect evaluation boundaries.

### Potential Implementations

- DescriptiveStatisticsAnalyzer.
- TemporalAnalyzer.
- DistributionAnalyzer.

## 11. FeatureGenerator

**Interface ID:** IF-007

**Owner:** Feature Engineering

### Purpose

Generate predictive features within explicit information availability boundaries.

### Proposed Signature

```python
class FeatureGenerator(Protocol):

    def generate(
        self,
        dataset: Dataset,
        context: FeatureContext,
    ) -> FeatureDataset:
        ...
```

### Behavioral Requirements

- Feature generation must respect the forecast origin.
- Observation keys must remain aligned with generated features.
- Future target observations must not be accessed.
- Feature metadata must describe generated variables.
- Training and forecasting feature schemas must remain compatible.

### Potential Implementations

- LagFeatureGenerator.
- RollingFeatureGenerator.
- CalendarFeatureGenerator.

Stateful feature transformations may require a separate fitted transformation contract.

## 12. ForecastingModel

**Interface ID:** IF-008

**Owner:** Predictive Modeling

### Purpose

Represent interchangeable forecasting model implementations.

### Proposed Signature

```python
class ForecastingModel(Protocol):

    def fit(
        self,
        dataset: FeatureDataset,
    ) -> None:
        ...

    def predict(
        self,
        request: ForecastRequest,
    ) -> ForecastResult:
        ...
```

### Behavioral Requirements

- Training must use eligible observations only.
- Predictions must respect the requested forecast horizon.
- Prediction results must preserve temporal and series identifiers.
- Prediction values must satisfy configured domain constraints.
- Prediction operations must not access unavailable future targets.
- Model metadata must identify the training context.
- Invalid lifecycle operations must be rejected.

### Forecasting Strategy Considerations

The abstraction must accommodate:

- Statistical baseline models.
- Feature-based machine learning models.
- Direct multi-step forecasting.
- Recursive forecasting.
- Multiple time series.

ForecastRequest may provide eligible historical observations, known-future explanatory variables, prepared features, and the forecast context.

The exact allocation of responsibilities between forecasting models and multi-step forecasting strategies remains subject to detailed design.

### Potential Implementations

- NaiveForecastingModel.
- SeasonalNaiveForecastingModel.
- MovingAverageForecastingModel.
- RandomForestForecastingModel.
- LightGBMForecastingModel.

The MVP requires at least one baseline model and one machine learning model.

## 13. ModelFactory

**Interface ID:** IF-009

**Owner:** Predictive Modeling

### Purpose

Construct independent forecasting model instances.

### Proposed Signature

```python
class ModelFactory(Protocol):

    def create(self) -> ForecastingModel:
        ...
```

### Behavioral Requirements

- Each invocation must return an independent model instance.
- Newly created models must not contain fitted state from previous experiments.
- Model parameters must be consistent with the validated model configuration.
- Construction failures must be communicated explicitly.

### Design Considerations

Independent model construction is required to prevent fitted state from leaking between evaluation windows.

Simple callable factories may satisfy this requirement without introducing unnecessary factory classes.

## 14. EvaluationMetric

**Interface ID:** IF-010

**Owner:** Model Evaluation

### Purpose

Represent a predictive performance measurement strategy.

### Proposed Signature

```python
class EvaluationMetric(Protocol):

    @property
    def name(self) -> str:
        ...

    @property
    def direction(self) -> OptimizationDirection:
        ...

    def calculate(
        self,
        observations: EvaluationObservations,
    ) -> MetricResult:
        ...
```

### Behavioral Requirements

- Observed and predicted values must be aligned.
- Metric definitions must remain consistent across evaluations.
- Undefined metric values must be represented explicitly.
- Optimization direction must be identifiable.
- Metric calculation must not modify evaluation inputs.

### Potential Implementations

- MeanAbsoluteError.
- RootMeanSquaredError.
- WeightedAbsolutePercentageError.
- ForecastBias.
- WeightedRootMeanSquaredScaledError.

Metrics requiring historical scales, weights, or aggregation hierarchies must declare those requirements explicitly.

## 15. TemporalSplitter

**Interface ID:** IF-011

**Owner:** Model Evaluation

### Purpose

Generate chronological training and validation windows.

### Proposed Signature

```python
class TemporalSplitter(Protocol):

    def split(
        self,
        dataset: Dataset,
    ) -> Sequence[EvaluationWindow]:
        ...
```

### Behavioral Requirements

- Training periods must precede validation periods.
- Training and validation observations must not overlap within a window.
- Configured temporal gaps must be respected.
- Evaluation windows must be reproducible.
- Reserved final evaluation periods must remain excluded from model selection.

### Potential Implementations

- HoldoutTemporalSplitter.
- ExpandingWindowSplitter.
- SlidingWindowSplitter.

## 16. ModelEvaluator

**Interface ID:** IF-012

**Owner:** Model Evaluation

### Purpose

Evaluate forecasting models through temporally valid experiments.

### Proposed Signature

```python
class ModelEvaluator(Protocol):

    def evaluate(
        self,
        model_factory: ModelFactory,
        dataset: Dataset,
    ) -> EvaluationResult:
        ...
```

### Behavioral Requirements

- Each evaluation window must use isolated model state.
- Fitted preprocessing and feature transformation state must remain isolated.
- Forecasting must use only eligible information.
- Predictions must be aligned with observed outcomes.
- Evaluation results must preserve metric and temporal context.

### Design Considerations

The evaluator may receive temporal splitters, metrics, and transformation factories through dependency injection.

The evaluator coordinates experimentation but must not implement predictive algorithms.

## 17. ModelSelectionStrategy

**Interface ID:** IF-013

**Owner:** Model Evaluation

### Purpose

Compare evaluated models and select an appropriate candidate according to documented criteria.

### Proposed Signature

```python
class ModelSelectionStrategy(Protocol):

    def select(
        self,
        results: Sequence[EvaluationResult],
    ) -> ModelComparisonResult:
        ...
```

### Behavioral Requirements

- Candidate evaluation conditions must be compatible.
- Selection criteria must be explicit.
- Undefined metrics must be handled consistently.
- Selection must be reproducible.
- Reserved final evaluation results must not influence candidate selection.

### Potential Implementations

- PrimaryMetricSelectionStrategy.
- MultiMetricSelectionStrategy.

The initial MVP may use a single primary selection metric with documented tie-breaking rules.

## 18. DecisionStrategy

**Interface ID:** IF-014

**Owner:** Decision Engine

### Purpose

Convert predictive results into business recommendations.

### Proposed Signature

```python
class DecisionStrategy(Protocol):

    def evaluate(
        self,
        forecast: ForecastResult,
        context: DecisionContext,
    ) -> DecisionResult:
        ...
```

### Behavioral Requirements

- Recommendations must remain traceable to their originating forecasts.
- Business assumptions must be explicit.
- Simulated parameters must be distinguishable from observed values.
- Business constraints must be validated.
- Recommendations must communicate relevant limitations.

### Potential Implementations

- InventoryReplenishmentStrategy.
- WorkforcePlanningStrategy.
- BudgetPlanningStrategy.

Only inventory replenishment is included in the initial MVP.

## 19. ReportGenerator

**Interface ID:** IF-015

**Owner:** Reporting

### Purpose

Generate understandable representations of analytical and predictive results.

### Proposed Signature

```python
class ReportGenerator(Protocol):

    def generate(
        self,
        context: ReportContext,
    ) -> ReportResult:
        ...
```

### Behavioral Requirements

- Reports must preserve the meaning of source results.
- Relevant assumptions and limitations must be included.
- Report generation must not recalculate predictive results unnecessarily.
- Physical artifact persistence must remain delegated.

### Potential Implementations

- DataQualityReportGenerator.
- EvaluationReportGenerator.
- ForecastReportGenerator.
- BusinessDecisionReportGenerator.

## 20. ConfigurationLoader

**Interface ID:** IF-016

**Owner:** Configuration

### Purpose

Load external configuration representations.

### Proposed Signature

```python
class ConfigurationLoader(Protocol):

    def load(
        self,
        source: Path,
    ) -> Mapping[str, object]:
        ...
```

### Behavioral Requirements

- Configuration loading must not execute arbitrary source code.
- Invalid configuration syntax must be reported explicitly.
- Loaded values must be suitable for subsequent validation.
- Sensitive configuration values must not be exposed through logs.

### Potential Implementations

- YamlConfigurationLoader.

Configuration validation remains a separate responsibility.

## 21. ArtifactStore

**Interface ID:** IF-017

**Owner:** Application

### Purpose

Persist framework execution artifacts through an explicit storage boundary.

### Proposed Signature

```python
class ArtifactStore(Protocol):

    def save(
        self,
        artifact: ArtifactPayload,
    ) -> ArtifactReference:
        ...
```

### Behavioral Requirements

- Successfully persisted resources must produce valid references.
- Artifact identifiers must remain unique within their defined scope.
- Persistence failures must not be reported as successful operations.
- Sensitive resource information must not be exposed.
- Storage implementations must respect execution output boundaries.

### Potential Implementations

- LocalArtifactStore.

Remote storage implementations are outside the initial MVP scope.

## 22. ModelRepository

**Interface ID:** IF-018

**Owner:** Predictive Modeling

### Purpose

Persist and restore supported trained forecasting models.

### Proposed Signature

```python
class ModelRepository(Protocol):

    def save(
        self,
        model: ForecastingModel,
    ) -> ArtifactReference:
        ...

    def load(
        self,
        reference: ArtifactReference,
    ) -> ForecastingModel:
        ...
```

### Behavioral Requirements

- Persisted models must preserve their required trained state.
- Restored models must remain compatible with their expected feature schemas.
- Unsupported model formats must be rejected explicitly.
- Model implementation and dependency compatibility must be considered.
- Untrusted serialized model artifacts must not be loaded through unsafe deserialization mechanisms.

### Design Considerations

Model persistence may require implementation-specific serializers.

A generic repository must not assume that every forecasting model supports the same serialization mechanism.

## 23. Supporting Data Contracts

The behavioral interfaces introduce potential supporting contracts that complement the previously defined data contract inventory.

| Contract               | Proposed Owner      | Purpose                                             |
| ---------------------- | ------------------- | --------------------------------------------------- |
| DataSource             | Data Ingestion      | Describe external data sources and loading options. |
| FeatureContext         | Feature Engineering | Describe feature generation boundaries.             |
| ForecastRequest        | Predictive Modeling | Provide eligible forecasting inputs.                |
| OptimizationDirection  | Model Evaluation    | Describe metric optimization behavior.              |
| EvaluationObservations | Model Evaluation    | Represent aligned observations and predictions.     |
| MetricResult           | Model Evaluation    | Represent metric calculation outcomes.              |
| DecisionContext        | Decision Engine     | Describe business decision parameters.              |
| ReportContext          | Reporting           | Aggregate report generation inputs.                 |
| ArtifactPayload        | Application         | Represent content intended for persistence.         |

These contracts are proposed additions and must be reconciled with the existing data contract design before implementation.

## 24. Component Lifecycle

### 24.1 Stateless Components

Stateless components must not retain execution-specific mutable state unnecessarily.

Examples include deterministic validation rules, sorting operations, and simple evaluation metrics.

### 24.2 Stateful Components

Stateful components may retain learned parameters or trained model state.

Examples include fitted transformers, forecasting models, and fitted feature transformations.

### 24.3 Lifecycle Rules

- Stateful components must document their initialization requirements.
- Fitting must occur before operations that require fitted state.
- Evaluation windows must not share fitted state.
- Independent experiments must use independent component instances.
- Invalid lifecycle operations must produce meaningful errors.
- Component reset behavior must be documented when supported.

## 25. Dependency Injection

Concrete dependencies must be assembled at an explicit composition boundary.

High-level components should receive dependencies through their constructors or explicit method parameters.

```mermaid
flowchart TD
    CONFIG[Validated Configuration]
    COMPOSITION[Composition Boundary]
    PIPELINE[Pipeline Orchestrator]
    ADAPTER[DataAdapter]
    MODEL[ForecastingModel]
    EVALUATOR[ModelEvaluator]
    DECISION[DecisionStrategy]
    STORAGE[ArtifactStore]

    CONFIG --> COMPOSITION
    COMPOSITION --> PIPELINE

    PIPELINE --> ADAPTER
    PIPELINE --> MODEL
    PIPELINE --> EVALUATOR
    PIPELINE --> DECISION
    PIPELINE --> STORAGE
```

The diagram represents conceptual dependency injection relationships rather than final constructor signatures.

The pipeline must not construct dataset-specific or algorithm-specific dependencies internally.

## 26. Interface Ownership and Dependency Rules

- Behavioral contracts must belong to the modules that own or consume their capabilities.
- Infrastructure implementations must satisfy the corresponding consumer contracts.
- Core must not become a centralized repository for unrelated interfaces.
- Components must depend only on the capabilities they require.
- Circular module dependencies must be prevented.
- Public contracts must not expose unnecessary implementation details.

Shared contracts that create circular dependencies must be relocated to an appropriate lower-level boundary.

The final placement of artifact-related contracts requires particular attention because they are consumed by multiple architectural groups.

## 27. Contract Testing

Interchangeable implementations must satisfy common behavioral tests.

Contract testing should cover:

- Valid input handling.
- Invalid input rejection.
- Output contract compatibility.
- Lifecycle behavior.
- Input mutation expectations.
- Temporal integrity.
- Error behavior.
- Reproducibility where applicable.

Each concrete implementation may additionally require implementation-specific tests.

## 28. MVP Implementation Strategy

Interfaces must be introduced incrementally alongside their consumers and concrete implementations.

The initial implementation should prioritize:

1. Data source loading.
2. Dataset adaptation.
3. Data validation.
4. Data preprocessing.
5. Temporal feature generation.
6. Forecasting models.
7. Temporal evaluation.
8. Business decision strategies.
9. Reporting and persistence.
10. Pipeline integration.

The framework must avoid implementing speculative abstractions without concrete use cases.

## 29. Pending Design Decisions

- Final method signatures.
- Supporting data contract definitions.
- Stateful transformation lifecycle.
- Multi-step forecasting strategy ownership.
- Model factory representation.
- Evaluation context requirements.
- Model serialization mechanisms.
- Artifact contract ownership.
- Exception hierarchy.
- Component registration mechanisms.
- Final physical package structure.

The proposed signatures are architectural specifications and are not yet production-ready Python implementations.

## 30. Document Status

| Attribute         | Value                                                           |
| ----------------- | --------------------------------------------------------------- |
| Version           | 0.1.0                                                           |
| Status            | Proposed                                                        |
| Project phase     | Framework Architecture Design                                   |
| Design activity   | Interfaces and Abstractions                                     |
| Related documents | high_level_architecture.md, module_design.md, data_contracts.md |
| Next activity     | Design Patterns                                                 |

This document establishes the proposed behavioral abstraction foundation of the Business Predictive Framework.
