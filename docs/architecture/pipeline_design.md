# Data Processing Flow and Pipeline Design

## 1. Introduction

### 1.1 Purpose

This document defines the proposed execution lifecycle, data processing flow, temporal evaluation strategy, forecasting workflow, failure handling, and artifact generation mechanisms of the Business Predictive Framework.

### 1.2 Objectives

- Establish a reproducible execution lifecycle.
- Coordinate specialized framework components.
- Preserve temporal data integrity.
- Prevent data leakage.
- Support interchangeable predictive implementations.
- Enable configurable forecasting experiments.
- Generate traceable analytical and business outputs.
- Manage execution failures consistently.
- Maintain computational efficiency.

### 1.3 Scope

The initial pipeline focuses on supervised time series forecasting through in-process batch execution.

Distributed processing, asynchronous workflow scheduling, and external orchestration platforms are outside the initial MVP scope.

## 2. Execution Phases

| ID     | Phase                                | Primary Responsibility                        |
| ------ | ------------------------------------ | --------------------------------------------- |
| PF-001 | Initialization                       | Configuration and component composition       |
| PF-002 | Data Preparation                     | Ingestion and structural preprocessing        |
| PF-003 | Exploratory Analysis                 | Descriptive analysis of eligible observations |
| PF-004 | Model Experimentation                | Temporal backtesting and model evaluation     |
| PF-005 | Model Selection and Final Evaluation | Candidate comparison and reserved evaluation  |
| PF-006 | Production Forecasting               | Final training and future predictions         |
| PF-007 | Business Decisions and Reporting     | Recommendations and artifact generation       |

The pipeline orchestrator coordinates these phases without implementing their specialized analytical behavior.

## 3. High-Level Execution Flow

```mermaid
flowchart TD
    START([Start])
    CONFIG[Load and Validate Configuration]
    COMPOSE[Compose Components]
    INGEST[Data Ingestion]
    PREPROCESS[Structural Preprocessing]
    PLAN[Temporal Partition Planning]
    EXPLORE[Development Data Exploration]
    EXPERIMENT[Model Experimentation]
    COMPARE[Model Comparison]
    SELECT[Model Selection]
    FINALTEST[Reserved Final Evaluation]
    REFIT[Final Model Training]
    FORECAST[Future Forecasting]
    DECISION[Business Decision Strategy]
    REPORT[Report Generation]
    STORAGE[Artifact Persistence]
    COMPLETE([Completed])

    START --> CONFIG
    CONFIG --> COMPOSE
    COMPOSE --> INGEST
    INGEST --> PREPROCESS
    PREPROCESS --> PLAN
    PLAN --> EXPLORE
    EXPLORE --> EXPERIMENT
    EXPERIMENT --> COMPARE
    COMPARE --> SELECT
    SELECT --> FINALTEST
    FINALTEST --> REFIT
    REFIT --> FORECAST
    FORECAST --> DECISION
    DECISION --> REPORT
    REPORT --> STORAGE
    STORAGE --> COMPLETE
```

Critical failures may terminate execution at any phase.

## 4. Initialization

**Phase ID:** PF-001

### Responsibilities

- Load external execution configuration.
- Validate configuration syntax and semantics.
- Resolve supported component identifiers.
- Construct component implementations and factories.
- Initialize execution logging.
- Create execution identifiers.
- Establish output destinations.
- Initialize execution metadata.

### Inputs

- Configuration reference.
- Execution request.
- Supported component registrations.

### Outputs

- Validated configuration.
- ExecutionContext.
- Composed pipeline dependencies.

### Validation Requirements

- Required configuration parameters must be present.
- Unsupported component identifiers must be rejected.
- Invalid parameter combinations must be rejected.
- Output destinations must be valid.
- Component construction must not execute arbitrary configuration-provided code.

Configuration loading and component construction must occur outside the pipeline orchestrator.

## 5. Data Preparation

**Phase ID:** PF-002

### 5.1 Data Ingestion

The ingestion workflow must:

1. Resolve configured data sources.
2. Load required source data.
3. Validate source schemas.
4. Apply configured source-level filters.
5. Perform dataset-specific transformations.
6. Integrate related source representations.
7. Validate source relationship cardinality.
8. Produce standardized dataset contracts.
9. Record source metadata and ingestion warnings.

### 5.2 Structural Preprocessing

Structural preprocessing must perform operations that do not learn parameters from future observations.

Potential operations include:

- Data type normalization.
- Timestamp parsing.
- Deterministic temporal ordering.
- Duplicate detection.
- Observation-level integrity validation.
- Schema validation.
- Missing-value detection.

Structural preprocessing must not introduce information from later observations into earlier temporal partitions.

Operations that learn parameters from data must be deferred to the corresponding training context.

### 5.3 M5 Dataset Integration

The initial M5 adapter is expected to:

- Load historical sales observations.
- Load calendar information.
- Load commercial price information.
- Apply configured store and product filters.
- Convert selected historical sales into long format.
- Integrate calendar records using daily identifiers.
- Integrate price records using product, store, and commercial week identifiers.
- Validate join cardinality.
- Preserve legitimate zero-valued sales observations.

Product selection must use explicit identifiers or deterministic rules that do not depend on reserved evaluation outcomes.

### 5.4 Memory Efficiency

Dataset filtering should occur before expensive transformations whenever practical.

The adapter should avoid materializing unnecessary historical observations.

The MVP selection of 50 product-store series with 1,941 historical days is expected to produce 97,050 observations before preprocessing adjustments.

### Outputs

- IngestionResult.
- PreprocessingResult.
- Standardized historical dataset.
- Eligible future explanatory information.
- Data quality findings.

## 6. Temporal Partition Planning

Temporal partitions must be established before exploratory activities that influence model development.

Historical observations will be divided into:

- Development observations.
- Reserved final evaluation observations.

Development observations may be further partitioned into chronological training and validation windows.

Future forecasting observations must remain separate from historical target observations.

### Proposed MVP Evaluation Parameters

| Parameter                         | Proposed Value   |
| --------------------------------- | ---------------- |
| Evaluation strategy               | Expanding window |
| Backtesting windows               | 3                |
| Validation horizon                | 28 days          |
| Window step                       | 28 days          |
| Reserved final evaluation horizon | 28 days          |
| Future forecast horizon           | 28 days          |
| Temporal gap                      | 0 days           |

These values must remain externally configurable.

The splitter must reject configurations that cannot produce valid temporal partitions.

## 7. Exploratory Analysis

**Phase ID:** PF-003

### Responsibilities

- Generate descriptive statistics.
- Analyze target distributions.
- Analyze missing-value patterns.
- Analyze zero-valued observations.
- Identify temporal trends and seasonality.
- Generate exploratory visualizations.
- Document relevant analytical findings.

### Temporal Restrictions

Exploration used for feature selection, model selection, or parameter tuning must exclude reserved final evaluation observations.

For strictly unbiased window-level experimentation, any data-driven feature selection or preprocessing decisions must also respect the training boundaries of the relevant evaluation windows.

Retrospective descriptive reporting may include broader historical information after model development decisions have been finalized, provided its scope is explicitly documented.

### Outputs

- ExplorationResult.
- Statistical summaries.
- Visualization payloads.
- Analysis scope metadata.

## 8. Model Experimentation

**Phase ID:** PF-004

### 8.1 Experiment Definition

An experiment represents the evaluation of a configured model candidate under a specific temporal evaluation window.

Each experiment must identify:

- Model candidate.
- Model parameters.
- Evaluation window.
- Training observations.
- Forecast origin.
- Forecast horizon.
- Feature configuration.
- Random seed where applicable.

### 8.2 Experiment Execution

For each model candidate and evaluation window:

1. Create independent model and fitted transformation instances.
2. Select eligible training observations.
3. Isolate validation target observations.
4. Fit required preprocessing transformations using training observations only.
5. Apply fitted transformations without refitting.
6. Generate eligible training features.
7. Train the forecasting model.
8. Construct a forecasting request without future target observations.
9. Generate forecasts for the validation horizon.
10. Align forecasts with observed validation outcomes.
11. Calculate configured evaluation metrics.
12. Record experiment results and warnings.

### 8.3 Experiment Flow

```mermaid
flowchart TD
    START([Experiment Start])
    CREATE[Create Independent Components]
    PARTITION[Partition Historical Data]
    FIT[Fit Training Transformations]
    FEATURES[Generate Training Features]
    TRAIN[Train Model]
    REQUEST[Build Forecast Request]
    PREDICT[Generate Validation Forecast]
    ALIGN[Align Forecast and Actual Values]
    METRICS[Calculate Metrics]
    RESULT[Record Experiment Result]
    END([Experiment Complete])

    START --> CREATE
    CREATE --> PARTITION
    PARTITION --> FIT
    FIT --> FEATURES
    FEATURES --> TRAIN
    TRAIN --> REQUEST
    REQUEST --> PREDICT
    PREDICT --> ALIGN
    ALIGN --> METRICS
    METRICS --> RESULT
    RESULT --> END
```

### 8.4 State Isolation

Every evaluation window must use independent fitted model state.

Stateful preprocessing and feature transformations must also remain isolated.

Factories must not return previously fitted instances for independent experiments.

### 8.5 Experiment Failure Handling

A failed candidate experiment must produce identifiable failure information.

A candidate with incomplete required evaluation windows must not be ranked as directly comparable to fully evaluated candidates.

Execution may continue when sufficient valid candidates remain and the configured evaluation requirements can still be satisfied.

### Outputs

- EvaluationResult.
- Per-window metric results.
- Candidate evaluation summaries.
- Experiment metadata.
- Failure information where applicable.

## 9. Model Evaluation Strategy

### 9.1 Chronological Evaluation

Training observations must precede validation observations.

Randomized train-test splitting must not be used for the initial forecasting workflow.

### 9.2 Expanding Window Evaluation

The initial evaluation strategy will use expanding training windows and fixed validation horizons.

Each subsequent window includes additional eligible historical observations.

### 9.3 M5 Proposed Evaluation Windows

| Window              | Training End | Validation Start | Validation End |
| ------------------- | ------------ | ---------------- | -------------- |
| Window 1            | 2016-01-31   | 2016-02-01       | 2016-02-28     |
| Window 2            | 2016-02-28   | 2016-02-29       | 2016-03-27     |
| Window 3            | 2016-03-27   | 2016-03-28       | 2016-04-24     |
| Reserved Final Test | 2016-04-24   | 2016-04-25       | 2016-05-22     |

The initial training start is 2011-01-29.

These dates represent the proposed evaluation configuration for the M5 case study and must not be hardcoded into reusable evaluation components.

### 9.4 Evaluation Metrics

The framework should support configurable evaluation metrics.

Initial candidate metrics include:

- Mean Absolute Error.
- Root Mean Squared Error.
- Weighted Absolute Percentage Error.
- Forecast Bias.

WRMSSE may be introduced when its required historical scales, weights, and aggregation hierarchies are available and validated.

### 9.5 Metric Integrity

- Predictions and observations must align using series and temporal identifiers.
- Compared models must use compatible evaluation conditions.
- Undefined metrics must include explicit reasons.
- Aggregation methods must be documented.
- Zero-valued observations must remain eligible for evaluation.
- Missing predictions must not be silently excluded from comparison.

## 10. Model Selection and Final Evaluation

**Phase ID:** PF-005

### 10.1 Model Comparison

Candidate models must be compared using compatible development evaluation results.

The comparison must consider:

- Configured primary metric.
- Metric optimization direction.
- Evaluation completeness.
- Baseline performance.
- Documented tie-breaking rules.

### 10.2 Model Selection

The selected model must belong to the successfully evaluated candidate set.

The framework must record the selection rationale.

The initial proposed primary metric is MAE, with additional metrics retained for interpretation.

Final metric selection remains configurable.

### 10.3 Reserved Final Evaluation

After candidate selection:

1. Freeze the selected model configuration.
2. Create independent model and transformation instances.
3. Fit components using development observations.
4. Generate forecasts for the reserved evaluation horizon.
5. Compare predictions against reserved observed outcomes.
6. Record final evaluation results.

Reserved evaluation results must not be used to select alternative candidates or tune parameters within the same experiment.

If further model development occurs using these results, the reserved evaluation can no longer be considered an untouched final test.

### 10.4 Performance Interpretation

The framework must report whether the selected model improves upon the baseline under comparable evaluation conditions.

The framework must not guarantee that a machine learning model outperforms a simpler baseline.

A final baseline comparison may be generated using the same reserved evaluation period without using the results to change the selected model.

### Outputs

- ModelComparisonResult.
- Selected model configuration.
- Reserved final evaluation results.
- Model selection rationale.

## 11. Production Forecasting

**Phase ID:** PF-006

### 11.1 Final Training

Following reserved evaluation, the selected model configuration may be fitted using all eligible historical observations.

The workflow must:

- Create independent model and transformation instances.
- Fit preprocessing transformations.
- Generate eligible training features.
- Train the selected model.
- Record final model metadata.

### 11.2 Forecast Request

The forecast request must identify:

- Forecast origin.
- Forecast horizon.
- Forecast frequency.
- Eligible historical observations.
- Series identifiers.
- Known-future explanatory variables.
- Feature availability information.

Future target observations must not be included.

### 11.3 Multi-Step Forecasting

The framework must support forecasting horizons greater than one observation.

Potential strategies include:

- Recursive forecasting.
- Direct forecasting.
- Multi-output forecasting.

The initial feature-based machine learning implementation is expected to use recursive forecasting.

Baseline models may implement their own compatible multi-step forecasting behavior.

### 11.4 Recursive Forecasting Flow

```mermaid
flowchart TD
    START([Start Forecast])
    HISTORY[Eligible Historical Observations]
    CONTEXT[Forecast Context]
    FEATURES[Generate Next-Step Features]
    PREDICT[Predict Next Observation]
    VALIDATE[Validate Prediction]
    APPEND[Append Prediction to Forecast History]
    CHECK{Horizon Completed?}
    RESULT[Build ForecastResult]
    END([Forecast Complete])

    START --> HISTORY
    HISTORY --> CONTEXT
    CONTEXT --> FEATURES
    FEATURES --> PREDICT
    PREDICT --> VALIDATE
    VALIDATE --> APPEND
    APPEND --> CHECK
    CHECK -->|No| FEATURES
    CHECK -->|Yes| RESULT
    RESULT --> END
```

Recursive forecasting must distinguish predicted historical values from actual observed values.

Actual future target observations must never replace intermediate predictions during validation forecasting.

### 11.5 M5 Future Forecast

| Parameter            | Value      |
| -------------------- | ---------- |
| Historical start     | 2011-01-29 |
| Forecast origin      | 2016-05-22 |
| Forecast start       | 2016-05-23 |
| Forecast end         | 2016-06-19 |
| Forecast horizon     | 28 days    |
| Selected series      | 50         |
| Expected predictions | 1,400      |

### Outputs

- Trained forecasting model.
- ModelMetadata.
- ForecastResult.
- Forecast generation metadata.

## 12. Feature Availability and Leakage Prevention

Predictive information must be classified according to its availability at the forecast origin.

| Information Type               | Usage Rule                                              |
| ------------------------------ | ------------------------------------------------------- |
| Historical target observations | Available up to the information cutoff                  |
| Static explanatory variables   | Available when known at the forecast origin             |
| Calendar variables             | Available when known in advance                         |
| Future commercial prices       | Available only when advance availability is established |
| Future actual targets          | Prohibited during forecasting                           |
| Intermediate predictions       | Available for recursive forecasting                     |

The existence of a future explanatory value in a source dataset does not establish that the value would have been known at the forecast origin.

### Mandatory Controls

- Explicit chronological partitions.
- Explicit forecast origins.
- Training-only fitting of learned transformations.
- Independent fitted state per evaluation window.
- Forecast requests without future actual targets.
- Consistent feature schemas.
- Temporal availability validation.
- Reserved evaluation isolation.

## 13. Business Decision Generation

**Phase ID:** PF-007

### 13.1 Decision Workflow

1. Receive validated forecast results.
2. Load configured business simulation parameters.
3. Validate decision inputs.
4. Apply the selected business decision strategy.
5. Generate recommendations.
6. Record assumptions and limitations.
7. Produce DecisionResult.

### 13.2 Inventory Replenishment

The initial business strategy will simulate inventory replenishment.

Potential inputs include:

- Forecast demand during the coverage period.
- Simulated inventory position.
- Simulated safety stock.
- Configured coverage period.

A proposed simplified replenishment rule is:

Recommended quantity = max(0, ceil(forecast demand + safety stock - inventory position))

Inventory position may include available inventory, outstanding replenishment orders, and backorders when those parameters are explicitly modeled.

The simplified MVP rule does not constitute a complete inventory optimization system.

### 13.3 Business Limitations

The M5 dataset provides observed sales rather than complete information about unconstrained demand.

Actual inventory levels, stockouts, supplier constraints, and replenishment costs are not available in the selected source data.

Business recommendations must therefore be presented as simulated decision-support outputs.

## 14. Reporting and Artifact Persistence

### 14.1 Report Generation

Reporting components must consume existing analytical and predictive results without unnecessarily recalculating them.

Reports should include:

- Dataset information.
- Data quality findings.
- Exploratory analysis.
- Model evaluation metrics.
- Candidate model comparison.
- Reserved final evaluation results.
- Future forecasts.
- Business recommendations.
- Assumptions and limitations.
- Execution metadata.

### 14.2 Artifact Persistence

Artifact persistence must occur through explicit storage contracts.

Potential artifacts include:

- Configuration snapshots.
- Data quality reports.
- Exploratory visualizations.
- Evaluation results.
- Forecast tables.
- Decision recommendation tables.
- Trained model state.
- Execution manifests.
- Execution logs.

Intermediate artifacts may be persisted throughout execution when configured.

Successful completion must require all mandatory artifacts to be persisted successfully.

### 14.3 Proposed Artifact Organization

```text
artifacts/
    runs/
        execution-id/
            configuration/
            data_quality/
            exploration/
            evaluation/
            models/
            forecasts/
            decisions/
            reports/
            logs/
            manifest.json
```

The final artifact naming conventions and serialization formats remain subject to infrastructure design.

## 15. Execution Lifecycle

### 15.1 Execution States

| State     | Description                                             |
| --------- | ------------------------------------------------------- |
| PENDING   | Execution initialized but not started                   |
| RUNNING   | Execution is in progress                                |
| COMPLETED | All mandatory execution requirements satisfied          |
| FAILED    | A critical execution requirement could not be satisfied |

Warnings must be recorded independently of execution status.

### 15.2 State Transitions

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> RUNNING
    PENDING --> FAILED
    RUNNING --> COMPLETED
    RUNNING --> FAILED
    COMPLETED --> [*]
    FAILED --> [*]
```

### 15.3 Stage Tracking

Each execution stage should record:

- Stage identifier.
- Start timestamp.
- Completion timestamp.
- Execution status.
- Duration.
- Relevant input references.
- Relevant output references.
- Warning information.
- Failure information where applicable.

## 16. Failure Handling

### 16.1 Critical Failures

Critical failures must prevent invalid downstream execution.

Examples include:

- Invalid configuration.
- Missing required data sources.
- Invalid mandatory schemas.
- Unrecoverable data integrity violations.
- Temporal leakage violations.
- Insufficient valid model candidates.
- Invalid forecast results.
- Mandatory artifact persistence failures.

### 16.2 Recoverable Conditions

Recoverable conditions may produce warnings without terminating execution.

Examples include:

- Missing optional explanatory values.
- Undefined secondary evaluation metrics.
- Optional visualization failures.
- Candidate model failures when sufficient valid candidates remain.

Recoverable behavior must follow explicit policies.

### 16.3 Failure Traceability

Failed executions should preserve available diagnostic information, completed stage summaries, and valid partial artifact references.

Partial results must not be presented as completed execution outputs.

Automatic execution resumption and distributed retry mechanisms are outside the initial MVP scope.

## 17. Execution Reproducibility

Each execution should preserve:

- Unique execution identifier.
- Validated configuration snapshot.
- Dataset references and fingerprints where practical.
- Dataset selection criteria.
- Temporal partitions.
- Model parameters.
- Feature configuration.
- Random seeds.
- Framework and dependency versions.
- Evaluation results.
- Generated artifact references.

Reproducibility must account for nondeterministic behavior in external libraries and execution environments.

## 18. Memory and Resource Management

The pipeline must avoid retaining unnecessary large intermediate representations.

Resource management principles include:

- Filter data before expensive transformations.
- Load only required columns where practical.
- Use appropriate data types.
- Avoid unnecessary DataFrame copies.
- Release intermediate results when no longer required.
- Persist large artifacts selectively.
- Execute model experiments sequentially in the initial MVP.

Parallel execution may be evaluated after establishing performance benchmarks.

## 19. Pipeline Result

The pipeline must return a structured PipelineResult containing:

- Execution identifier.
- Final execution status.
- Execution timestamps.
- Stage summaries.
- Model comparison information.
- Forecast references.
- Decision references.
- Artifact references.
- Execution warnings.
- Failure information where applicable.

Large intermediate datasets should not be embedded unnecessarily within the final result.

## 20. Testing Strategy

### 20.1 Execution Coordination

Validate stage ordering, component invocation, dependency substitution, and result propagation.

### 20.2 Temporal Integrity

Validate chronological partitions, forecast origins, training-only transformations, and future target isolation.

### 20.3 State Isolation

Validate independent model and transformation state between experiments.

### 20.4 Forecasting

Validate forecast horizon completeness, series alignment, prediction validity, and recursive forecasting behavior.

### 20.5 Failure Handling

Validate critical failure propagation, recoverable warnings, candidate failure handling, and partial artifact reporting.

### 20.6 End-to-End Execution

Validate the complete workflow using controlled datasets before executing the full M5 case study.

### 20.7 Dataset Independence

Validate execution using an additional forecasting dataset without modifying reusable pipeline components.

## 21. Acceptance Criteria

The pipeline design is considered acceptable when:

- Execution phases are explicitly defined.
- Component responsibilities remain separated.
- Temporal partitions are configurable.
- Reserved final evaluation remains isolated.
- Fitted state is independent between experiments.
- Forecast requests exclude future actual targets.
- Candidate models are evaluated under compatible conditions.
- Forecast results satisfy the requested horizon.
- Business recommendations remain traceable.
- Mandatory artifacts are persisted.
- Execution failures are identifiable.
- Reusable components remain independent of M5-specific structures.

## 22. Pending Design Decisions

- Final configuration schema.
- Exact model candidate selection.
- Final metric definitions and aggregation rules.
- Multi-step forecasting strategy ownership.
- Feature availability representation.
- Future explanatory data contracts.
- Component construction and registration.
- Artifact serialization formats.
- Detailed execution error hierarchy.
- Business simulation parameter definitions.
- Performance and resource benchmarks.

## 23. Document Status

| Attribute         | Value                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| Version           | 0.1.0                                                                                              |
| Status            | Proposed                                                                                           |
| Project phase     | Framework Architecture Design                                                                      |
| Design activity   | Data Processing Flow                                                                               |
| Related documents | high_level_architecture.md, module_design.md, data_contracts.md, interfaces.md, design_patterns.md |
| Next activity     | Configuration System                                                                               |

This document establishes the proposed execution and data processing lifecycle of the Business Predictive Framework.
