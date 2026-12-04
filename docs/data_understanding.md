# Data Understanding

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to present the findings obtained during the Data Understanding phase of the Business Predictive Framework project.

This phase establishes a technical and analytical foundation for the framework architecture, data ingestion, preprocessing, exploratory analysis, feature engineering, predictive modeling, and business decision-making.

### 1.2 Objectives

- Understand the structure and characteristics of the selected dataset.
- Identify relevant business entities and relationships.
- Evaluate data quality and consistency.
- Identify computational and analytical challenges.
- Determine dataset limitations.
- Establish preliminary technical requirements for the framework.
- Assess dataset suitability for the selected business problem.

## 2. Business Context

### 2.1 Business Problem

Retail organizations need to anticipate future product demand to improve inventory planning, reduce stock shortages, minimize excess inventory, and support operational decision-making.

Historical sales, commercial prices, calendar information, and external events can provide valuable information for predictive analysis.

### 2.2 Predictive Objective

The initial business case focuses on forecasting future daily product sales using historical observations and relevant explanatory variables.

Observed sales will be used as a proxy for product demand.

### 2.3 Business Decision

Predictive results will support inventory replenishment recommendations within a simulated business environment.

Since the dataset does not contain actual inventory levels, replenishment decisions will require explicitly defined simulation parameters.

## 3. Dataset Selection

### 3.1 Dataset Information

| Attribute         | Description               |
| ----------------- | ------------------------- |
| Dataset           | M5 Forecasting - Accuracy |
| Source            | Kaggle                    |
| Organization      | Walmart                   |
| Domain            | Retail                    |
| Data frequency    | Daily                     |
| Predictive task   | Time series forecasting   |
| Learning approach | Supervised learning       |
| Target variable   | Units sold                |

Source:

https://www.kaggle.com/competitions/m5-forecasting-accuracy/data

### 3.2 Selection Justification

The dataset was selected because it provides:

- Real-world historical retail sales.
- Multiple product categories and departments.
- Multiple stores and geographic locations.
- Commercial pricing information.
- Calendar and event information.
- A sufficiently large historical period.
- Opportunities for multivariate time series forecasting.
- Computational challenges relevant to scalable framework development.

The dataset provides a suitable environment for validating the framework without requiring access to proprietary enterprise systems.

## 4. Data Inventory

The dataset contains five CSV files with a combined approximate size of 429.61 MiB.

| File                       | Size (MiB) |      Rows | Columns |
| -------------------------- | ---------: | --------: | ------: |
| calendar.csv               |       0.10 |     1,969 |      14 |
| sales_train_evaluation.csv |     116.10 |    30,490 |   1,947 |
| sales_train_validation.csv |     114.45 |    30,490 |   1,919 |
| sample_submission.csv      |       4.99 |    60,980 |      29 |
| sell_prices.csv            |     193.97 | 6,841,121 |       4 |

### 4.1 Primary Data Sources

The initial case study will use:

- `sales_train_evaluation.csv`
- `calendar.csv`
- `sell_prices.csv`

The validation dataset contains overlapping historical observations and will not be combined with the evaluation dataset.

The submission dataset is specific to the original competition and is not required for the framework's internal output format.

## 5. Data Understanding Methodology

The analysis was conducted using a Jupyter Notebook:

`notebooks/01_data_understanding.ipynb`

The following activities were performed:

1. Dataset inventory.
2. Schema inspection.
3. Column and data type inspection.
4. Dataset dimension analysis.
5. Business entity analysis.
6. Temporal dimension analysis.
7. Price dimension analysis.
8. Historical sales quality analysis.

Python, Pandas, and NumPy were used to perform the analysis.

Large datasets were inspected using memory-efficient data types and chunk-based processing where appropriate.

## 6. Business Entity Analysis

### 6.1 Entity Summary

| Entity                    | Unique Values |
| ------------------------- | ------------: |
| Products                  |         3,049 |
| Categories                |             3 |
| Departments               |             7 |
| Stores                    |            10 |
| States                    |             3 |
| Product-store time series |        30,490 |

### 6.2 Product Distribution

| Category  | Products | Departments |
| --------- | -------: | ----------: |
| FOODS     |    1,437 |           3 |
| HOUSEHOLD |    1,047 |           2 |
| HOBBIES   |      565 |           2 |
| Total     |    3,049 |           7 |

### 6.3 Geographic Distribution

| State      | Stores |
| ---------- | -----: |
| California |      4 |
| Texas      |      3 |
| Wisconsin  |      3 |
| Total      |     10 |

### 6.4 Entity Integrity

| Validation                           | Result |
| ------------------------------------ | -----: |
| Duplicate sales identifiers          |      0 |
| Duplicate product-store combinations |      0 |
| Missing sales identifiers            |      0 |

The observed identifiers provide a consistent foundation for integrating sales, calendar, and commercial pricing information.

## 7. Temporal Dimension Analysis

### 7.1 Historical Coverage

| Attribute                   | Value      |
| --------------------------- | ---------- |
| Historical start date       | 2011-01-29 |
| Historical end date         | 2016-05-22 |
| Historical days             | 1,941      |
| Calendar end date           | 2016-06-19 |
| Total calendar days         | 1,969      |
| Additional forecasting days | 28         |
| Commercial weeks            | 282        |

### 7.2 Temporal Integrity

| Validation                      | Result |
| ------------------------------- | -----: |
| Missing calendar dates          |      0 |
| Duplicate calendar dates        |      0 |
| Duplicate day identifiers       |      0 |
| Unmatched historical sales days |      0 |

The calendar provides a continuous daily sequence covering the complete historical sales period and an additional 28-day forecasting horizon.

### 7.3 Commercial Events

The calendar contains four event categories:

- Cultural.
- National.
- Religious.
- Sporting.

| Event field  | Non-null values | Null values | Unique non-null values |
| ------------ | --------------: | ----------: | ---------------------: |
| event_name_1 |             162 |       1,807 |                     30 |
| event_type_1 |             162 |       1,807 |                      4 |
| event_name_2 |               5 |       1,964 |                      4 |
| event_type_2 |               5 |       1,964 |                      2 |

Missing event information represents the absence of a corresponding recorded event and must not automatically be treated as a data quality defect.

### 7.4 Technical Implications

- Preserve chronological ordering.
- Support configurable forecasting horizons.
- Generate calendar-based features.
- Use chronological training and evaluation partitions.
- Prevent temporal data leakage.
- Distinguish historical observations from future prediction periods.

## 8. Commercial Price Analysis

### 8.1 Price Statistics

| Metric              |        Value |
| ------------------- | -----------: |
| Total price records |    6,841,121 |
| Minimum price       |     0.01 USD |
| Maximum price       |   107.32 USD |
| Mean price          | 4.410952 USD |
| Median price        |     3.47 USD |
| Standard deviation  | 3.408814 USD |
| First quartile      |     2.18 USD |
| Third quartile      |     5.84 USD |

### 8.2 Price Data Quality

| Validation                                           | Result |
| ---------------------------------------------------- | -----: |
| Duplicate composite keys                             |      0 |
| Missing registered prices                            |      0 |
| Missing price identifiers                            |      0 |
| Zero registered prices                               |      0 |
| Negative registered prices                           |      0 |
| Unknown product identifiers                          |      0 |
| Unknown store identifiers                            |      0 |
| Unknown commercial weeks                             |      0 |
| Unknown product-store combinations                   |      0 |
| Product-store combinations without any price records |      0 |

### 8.3 Weekly Price Coverage

| Metric                                      |     Value |
| ------------------------------------------- | --------: |
| Product-store combinations                  |    30,490 |
| Commercial weeks                            |       282 |
| Theoretical product-store-week combinations | 8,598,180 |
| Observed price records                      | 6,841,121 |
| Unobserved product-store-week combinations  | 1,757,059 |
| Complete coverage combinations              |    10,932 |
| Incomplete coverage combinations            |    19,558 |
| Complete coverage percentage                |    35.85% |
| Incomplete coverage percentage              |    64.15% |
| Average weekly price coverage               |    79.56% |

Coverage was calculated against the complete calendar period, including the additional forecasting days.

### 8.4 Findings

Although registered prices contain no missing values, not every product-store combination has a registered price for every commercial week.

The absence of a price record is structurally different from a null value within an existing record.

Incomplete coverage may be associated with product availability, commercial activity, or product introduction periods. These explanations require further investigation.

### 8.5 Technical Implications

- Preserve historical sales when integrating price information.
- Distinguish missing price records from invalid price values.
- Avoid replacing missing prices with zero.
- Evaluate the relationship between price availability and sales activity.
- Apply context-aware missing value strategies.
- Use future prices only when they are available at the prediction origin.

## 9. Historical Sales Analysis

### 9.1 Sales Volume

| Metric                         |      Value |
| ------------------------------ | ---------: |
| Processed product-store series |     30,490 |
| Historical days                |      1,941 |
| Total sales observations       | 59,181,090 |
| Total units sold               | 66,927,173 |
| Maximum daily sales            |        763 |

### 9.2 Sales Distribution

| Observation Type |      Count | Percentage |
| ---------------- | ---------: | ---------: |
| Zero sales       | 40,241,819 |   67.9978% |
| Positive sales   | 18,939,271 |   32.0022% |
| Total            | 59,181,090 |       100% |

### 9.3 Sales Data Quality

| Validation        | Invalid Observations |
| ----------------- | -------------------: |
| Missing values    |                    0 |
| Negative values   |                    0 |
| Infinite values   |                    0 |
| Fractional values |                    0 |

All expected historical sales observations were successfully processed.

The analyzed sales values are consistent with non-negative integer quantities.

### 9.4 Zero Sales Observations

Approximately 68% of the historical sales observations are zero.

This characteristic may indicate the presence of intermittent demand, product introduction periods, product unavailability, or other commercial conditions.

The aggregate percentage does not establish that every product exhibits intermittent demand.

Additional product-level analysis will be performed during the Exploratory Data Analysis phase.

### 9.5 Technical Implications

- Preserve zero-valued observations.
- Distinguish zero sales from missing observations.
- Analyze demand patterns at the individual time series level.
- Evaluate models under sparse sales conditions.
- Avoid relying exclusively on percentage-based error metrics that are undefined for zero actual values.
- Compare predictive models against appropriate baseline methods.

## 10. Dataset Integration Strategy

### 10.1 Historical Sales Transformation

The historical sales dataset is represented in wide format, where each daily observation corresponds to a separate column.

The framework will transform these observations into long format.

The resulting representation will contain one row per product, store, and date.

### 10.2 Calendar Integration

Daily sales observations will be associated with calendar information through the day identifier.

Join key:

`d`

Expected cardinality:

Many-to-one.

### 10.3 Commercial Price Integration

The integrated sales and calendar dataset will be associated with commercial pricing information.

Composite join keys:

- `store_id`
- `item_id`
- `wm_yr_wk`

Expected cardinality:

Many-to-one, with optional matches.

A left join will preserve sales observations when a corresponding weekly price is unavailable.

### 10.4 Integration Validation

The preprocessing process must validate:

- Join cardinality.
- Referential integrity.
- Row count consistency.
- Duplicate observations.
- Missing join matches.
- Temporal consistency.
- Target variable preservation.

## 11. Computational Considerations

### 11.1 Dataset Scale

Transforming the complete historical sales dataset into long format would produce:

30,490 product-store combinations × 1,941 days = 59,181,090 observations.

Integrating additional features may significantly increase memory requirements.

### 11.2 Processing Strategies

The framework should support:

- Configurable dataset filtering.
- Selective column loading.
- Chunk-based processing.
- Memory-efficient data types.
- Early filtering before expensive transformations.
- Efficient dataset integration.
- Reusable intermediate artifacts.
- Reproducible execution.

### 11.3 Initial Experimental Scope

The approved initial case study will use:

| Parameter                         | Value   |
| --------------------------------- | ------- |
| Store                             | CA_1    |
| Product category                  | FOODS   |
| Product limit                     | 50      |
| Historical days                   | 1,941   |
| Forecasting horizon               | 28 days |
| Frequency                         | Daily   |
| Potential historical observations | 97,050  |
| Forecast observations             | 1,400   |

The selected subset represents approximately 0.164% of the complete historical sales observations.

Product selection must be reproducible and must not depend on information from future evaluation periods.

These parameters define the initial experiment rather than permanent framework limitations.

## 12. Dataset Limitations

### 12.1 Observed Sales and Actual Demand

Historical sales represent observed transactions rather than unconstrained customer demand.

The dataset does not allow direct measurement of unmet demand.

### 12.2 Inventory Information

Actual inventory levels, stockout information, outstanding purchase orders, and replenishment lead times are not available.

Inventory recommendations will therefore require simulated or externally supplied business parameters.

### 12.3 Price Availability

Weekly commercial price coverage is incomplete.

Missing price records require additional analysis before defining preprocessing strategies.

### 12.4 External Validity

The dataset represents a specific retail organization and historical period.

Predictive performance obtained from this dataset cannot automatically be generalized to other organizations or business environments.

### 12.5 Framework Generalization

Successful execution with M5 alone is insufficient to demonstrate framework reusability.

A second forecasting dataset with a different structure will be used to validate the generic architecture.

## 13. Preliminary Framework Requirements

| ID     | Requirement                                                   |
| ------ | ------------------------------------------------------------- |
| DU-001 | Support configurable data sources.                            |
| DU-002 | Separate dataset-specific adapters from reusable components.  |
| DU-003 | Validate input schemas and data integrity.                    |
| DU-004 | Support memory-efficient data ingestion.                      |
| DU-005 | Support configurable dataset filtering.                       |
| DU-006 | Support wide-to-long data transformations.                    |
| DU-007 | Validate dataset integration cardinality.                     |
| DU-008 | Preserve valid zero-valued observations.                      |
| DU-009 | Support context-aware missing value handling.                 |
| DU-010 | Support configurable temporal and target columns.             |
| DU-011 | Support multiple independent or related time series.          |
| DU-012 | Prevent temporal data leakage.                                |
| DU-013 | Support configurable forecasting horizons.                    |
| DU-014 | Support chronological model evaluation.                       |
| DU-015 | Support reproducible experiments.                             |
| DU-016 | Separate predictive models from business decision strategies. |
| DU-017 | Support integration with additional forecasting datasets.     |
| DU-018 | Generate analytical and predictive reports.                   |

These requirements are preliminary inputs for the Framework Architecture Design phase.

## 14. Risk Assessment

| Risk                               | Potential Impact                     | Mitigation                                                 |
| ---------------------------------- | ------------------------------------ | ---------------------------------------------------------- |
| Large dataset volume               | Excessive memory consumption         | Early filtering and efficient processing                   |
| High proportion of zero sales      | Reduced predictive performance       | Demand pattern analysis and baseline comparison            |
| Incomplete price coverage          | Missing explanatory features         | Context-aware preprocessing                                |
| Temporal data leakage              | Overestimated model performance      | Chronological validation and feature availability controls |
| Dataset-specific implementation    | Reduced framework reusability        | Generic contracts and dataset adapters                     |
| Missing inventory information      | Unrealistic business recommendations | Explicit simulation assumptions                            |
| Unrepresentative product selection | Biased experimental results          | Reproducible selection criteria                            |
| Model overfitting                  | Poor generalization                  | Temporal backtesting and baseline comparison               |

## 15. Conclusions

The M5 Forecasting dataset is suitable for the initial development and validation of the Business Predictive Framework.

The Data Understanding phase identified consistent entity identifiers, continuous temporal coverage, valid registered prices, and historical sales observations without missing or invalid numerical values.

However, the dataset presents relevant challenges, including incomplete commercial price coverage, a high proportion of zero sales, substantial computational requirements, and the absence of actual inventory information.

These findings establish the foundation for the framework architecture and subsequent implementation phases.

The framework must remain independent of the M5 dataset structure and support additional forecasting datasets through configurable contracts and interchangeable components.

## 16. Pending Activities

The following activities will be addressed during subsequent project phases:

- Define the final framework data contracts.
- Establish product selection criteria.
- Analyze individual demand patterns.
- Investigate missing price coverage.
- Define preprocessing strategies.
- Select and implement predictive models.
- Establish temporal backtesting configurations.
- Define inventory simulation parameters.
- Select a second forecasting dataset.
- Validate framework reusability.

## 17. Document Status

| Attribute        | Value                       |
| ---------------- | --------------------------- |
| Version          | 0.1.0                       |
| Status           | Initial draft               |
| Project phase    | Data Understanding          |
| Primary dataset  | M5 Forecasting              |
| Related notebook | 01_data_understanding.ipynb |
| Related document | data_dictionary.md          |

The findings and preliminary requirements will be used as inputs for the Framework Architecture Design phase.
