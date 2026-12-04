# Data Dictionary

## 1. Introduction

### 1.1 Purpose

This document describes the structure, semantics, data types, constraints, and relationships of the datasets used in the Business Predictive Framework.

It provides a technical reference for data ingestion, schema validation, preprocessing, feature engineering, and predictive modeling.

### 1.2 Scope

The initial data dictionary covers the M5 Forecasting dataset, selected as the first business case study for retail demand forecasting.

The original dataset schema is independent of the framework's internal data contracts. Dataset-specific structures will be standardized through configurable adapters and preprocessing components.

## 2. Dataset Overview

**Dataset:** M5 Forecasting - Accuracy

**Source:** https://www.kaggle.com/competitions/m5-forecasting-accuracy/data

**Domain:** Retail and supply chain management.

**Business objective:** Forecast future product sales to support inventory planning and replenishment decisions.

| File                       |      Rows | Columns | Role                                 |
| -------------------------- | --------: | ------: | ------------------------------------ |
| calendar.csv               |     1,969 |      14 | Temporal dimension                   |
| sell_prices.csv            | 6,841,121 |       4 | Commercial price dimension           |
| sales_train_evaluation.csv |    30,490 |   1,947 | Primary historical sales dataset     |
| sales_train_validation.csv |    30,490 |   1,919 | Alternative historical sales dataset |
| sample_submission.csv      |    60,980 |      29 | Competition submission template      |

The evaluation dataset is the primary historical sales source. The validation dataset contains overlapping historical observations and must not be appended to the evaluation dataset.

## 3. Historical Sales Dataset

### 3.1 Description

**File:** `sales_train_evaluation.csv`

**Granularity:** One row per product-store combination, with daily sales represented in wide format.

**Historical period:** 2011-01-29 to 2016-05-22.

**Primary key:** `id`

**Business key:** `item_id`, `store_id`

### 3.2 Data Dictionary

| Column         | Logical Type | Nullable | Description                                               |
| -------------- | ------------ | -------- | --------------------------------------------------------- |
| id             | String       | No       | Unique identifier of a product-store time series.         |
| item_id        | String       | No       | Unique product identifier.                                |
| dept_id        | String       | No       | Department identifier.                                    |
| cat_id         | String       | No       | Product category identifier.                              |
| store_id       | String       | No       | Store identifier.                                         |
| state_id       | String       | No       | State identifier.                                         |
| d_1 ... d_1941 | Integer      | No       | Number of units sold on the corresponding historical day. |

### 3.3 Validation Rules

- Sales identifiers must be unique.
- Product-store combinations must be unique.
- Identifier columns must not contain missing values.
- Daily sales must be non-negative integers.
- Daily sales must not contain missing or infinite values.
- Every daily sales column must have a corresponding calendar day identifier.
- Zero sales are valid observations and must not be automatically removed or imputed.

### 3.4 Observed Data Quality

| Metric                      |      Value |
| --------------------------- | ---------: |
| Product-store combinations  |     30,490 |
| Historical days             |      1,941 |
| Total observations          | 59,181,090 |
| Total units sold            | 66,927,173 |
| Zero sales observations     | 40,241,819 |
| Positive sales observations | 18,939,271 |
| Missing values              |          0 |
| Negative values             |          0 |
| Infinite values             |          0 |
| Fractional values           |          0 |
| Maximum daily sales         |        763 |

Approximately 68% of historical sales observations are zero.

## 4. Calendar Dataset

### 4.1 Description

**File:** `calendar.csv`

**Granularity:** One row per calendar day.

**Period:** 2011-01-29 to 2016-06-19.

**Primary key:** `d`

**Alternative unique key:** `date`

### 4.2 Data Dictionary

| Column       | Logical Type     | Nullable | Description                                              |
| ------------ | ---------------- | -------- | -------------------------------------------------------- |
| date         | Date             | No       | Calendar date.                                           |
| wm_yr_wk     | Integer          | No       | Walmart commercial week identifier.                      |
| weekday      | String           | No       | Name of the day of the week.                             |
| wday         | Integer          | No       | Numerical representation of the weekday.                 |
| month        | Integer          | No       | Calendar month.                                          |
| year         | Integer          | No       | Calendar year.                                           |
| d            | String           | No       | Day identifier associated with historical sales columns. |
| event_name_1 | String           | Yes      | Name of the primary recorded event.                      |
| event_type_1 | String           | Yes      | Category of the primary event.                           |
| event_name_2 | String           | Yes      | Name of the secondary recorded event.                    |
| event_type_2 | String           | Yes      | Category of the secondary event.                         |
| snap_CA      | Boolean / Binary | No       | SNAP purchasing indicator for California.                |
| snap_TX      | Boolean / Binary | No       | SNAP purchasing indicator for Texas.                     |
| snap_WI      | Boolean / Binary | No       | SNAP purchasing indicator for Wisconsin.                 |

### 4.3 Validation Rules

- Calendar dates must be unique.
- Day identifiers must be unique.
- Calendar dates must follow a continuous daily sequence.
- Month values must be between 1 and 12.
- Weekday identifiers must be between 1 and 7.
- SNAP indicators must contain binary values.
- Missing event values are permitted.
- Commercial week identifiers may appear in multiple calendar records.

### 4.4 Event Categories

| Category  | Description                          |
| --------- | ------------------------------------ |
| Cultural  | Cultural events and celebrations.    |
| National  | National holidays and events.        |
| Religious | Religious holidays and celebrations. |
| Sporting  | Sports-related events.               |

Missing event values indicate that no corresponding event was recorded.

### 4.5 Observed Data Quality

| Metric                          | Value |
| ------------------------------- | ----: |
| Calendar days                   | 1,969 |
| Historical sales days           | 1,941 |
| Additional forecasting days     |    28 |
| Commercial weeks                |   282 |
| Missing calendar dates          |     0 |
| Duplicate calendar dates        |     0 |
| Duplicate day identifiers       |     0 |
| Unmatched historical sales days |     0 |

## 5. Selling Prices Dataset

### 5.1 Description

**File:** `sell_prices.csv`

**Granularity:** One row per product, store, and commercial week.

**Composite primary key:** `store_id`, `item_id`, `wm_yr_wk`

### 5.2 Data Dictionary

| Column     | Logical Type | Nullable | Description                                    |
| ---------- | ------------ | -------- | ---------------------------------------------- |
| store_id   | String       | No       | Store identifier.                              |
| item_id    | String       | No       | Product identifier.                            |
| wm_yr_wk   | Integer      | No       | Walmart commercial week identifier.            |
| sell_price | Decimal      | No       | Registered weekly selling price in US dollars. |

### 5.3 Validation Rules

- Composite primary keys must be unique.
- Product and store identifiers must exist in the historical sales dataset.
- Commercial week identifiers must exist in the calendar dataset.
- Registered selling prices must be greater than zero.
- Registered selling prices must not contain missing values.
- Missing product-store-week combinations must not be automatically interpreted as zero prices.
- Price transformations must prevent temporal data leakage.

### 5.4 Observed Data Quality

| Metric                                 |     Value |
| -------------------------------------- | --------: |
| Price records                          | 6,841,121 |
| Product-store combinations             |    30,490 |
| Commercial weeks                       |       282 |
| Duplicate composite keys               |         0 |
| Missing registered prices              |         0 |
| Zero registered prices                 |         0 |
| Negative registered prices             |         0 |
| Minimum price                          |      0.01 |
| Maximum price                          |    107.32 |
| Average price                          |      4.41 |
| Median price                           |      3.47 |
| Complete price coverage combinations   |    10,932 |
| Incomplete price coverage combinations |    19,558 |
| Average weekly price coverage          |    79.56% |

The absence of a weekly price record must be distinguished from a missing value within an existing price record.

## 6. Historical Validation Dataset

**File:** `sales_train_validation.csv`

This dataset follows the same identifier structure and sales representation as the primary historical sales dataset.

| Column         | Logical Type | Nullable | Description                        |
| -------------- | ------------ | -------- | ---------------------------------- |
| id             | String       | No       | Validation time series identifier. |
| item_id        | String       | No       | Product identifier.                |
| dept_id        | String       | No       | Department identifier.             |
| cat_id         | String       | No       | Product category identifier.       |
| store_id       | String       | No       | Store identifier.                  |
| state_id       | String       | No       | State identifier.                  |
| d_1 ... d_1913 | Integer      | No       | Historical daily units sold.       |

This file is not required for the initial framework execution because its historical observations overlap with the evaluation dataset.

## 7. Submission Dataset

**File:** `sample_submission.csv`

This dataset defines the expected output structure for the original Kaggle competition.

| Column     | Logical Type | Description                                                    |
| ---------- | ------------ | -------------------------------------------------------------- |
| id         | String       | Forecast series identifier.                                    |
| F1 ... F28 | Numeric      | Forecast values for each day of the 28-day prediction horizon. |

The competition submission format is not a mandatory output contract for the framework.

## 8. Business Entities

### 8.1 Entity Summary

| Entity            | Identifier | Unique Values |
| ----------------- | ---------- | ------------: |
| Product           | item_id    |         3,049 |
| Department        | dept_id    |             7 |
| Category          | cat_id     |             3 |
| Store             | store_id   |            10 |
| State             | state_id   |             3 |
| Sales time series | id         |        30,490 |

### 8.2 Product Hierarchy

| Category  | Department  | Products |
| --------- | ----------- | -------: |
| FOODS     | FOODS_1     |      216 |
| FOODS     | FOODS_2     |      398 |
| FOODS     | FOODS_3     |      823 |
| HOBBIES   | HOBBIES_1   |      416 |
| HOBBIES   | HOBBIES_2   |      149 |
| HOUSEHOLD | HOUSEHOLD_1 |      532 |
| HOUSEHOLD | HOUSEHOLD_2 |      515 |

### 8.3 Geographic Hierarchy

| State | Stores                 |
| ----- | ---------------------- |
| CA    | CA_1, CA_2, CA_3, CA_4 |
| TX    | TX_1, TX_2, TX_3       |
| WI    | WI_1, WI_2, WI_3       |

## 9. Dataset Relationships

Historical sales must first be transformed from wide format to long format.

The resulting daily observations can then be integrated with the calendar and selling prices datasets.

| Source                    | Destination    | Join Keys                   | Cardinality                 |
| ------------------------- | -------------- | --------------------------- | --------------------------- |
| Daily sales               | Calendar       | d                           | Many-to-one                 |
| Daily sales with calendar | Selling prices | store_id, item_id, wm_yr_wk | Many-to-one, optional match |

Missing price matches must be preserved and evaluated during preprocessing.

## 10. Proposed Standardized Forecasting Schema

The following schema represents a preliminary proposal for standardized retail forecasting data.

It is not the final framework data contract.

| Field       | Logical Type       | Role                         |
| ----------- | ------------------ | ---------------------------- |
| date        | Date               | Temporal dimension           |
| item_id     | String             | Product identifier           |
| store_id    | String             | Store identifier             |
| units_sold  | Integer            | Target variable              |
| sell_price  | Decimal / Nullable | Commercial feature           |
| category    | String             | Optional product metadata    |
| department  | String             | Optional product metadata    |
| state       | String             | Optional geographic metadata |
| event_name  | String / Nullable  | Optional external feature    |
| event_type  | String / Nullable  | Optional external feature    |
| snap_active | Boolean            | Optional external feature    |

The retail-specific schema must not be imposed on unrelated forecasting datasets.

Generic forecasting contracts should support configurable temporal columns, entity identifiers, target variables, and optional features.

## 11. Data Limitations

- Historical sales represent observed transactions rather than unconstrained customer demand.
- Inventory levels are not available.
- Stockout information is not available.
- Unmet customer demand cannot be directly measured.
- Weekly price coverage is incomplete.
- A high proportion of historical sales observations are zero.
- Future commercial features must only be used when available at prediction time.
- Inventory replenishment decisions require simulated or externally provided inventory information.

## 12. Framework Design Considerations

The framework must:

- Separate dataset-specific schemas from generic data contracts.
- Support configurable column mappings.
- Preserve valid zero-valued observations.
- Apply context-aware missing value handling.
- Validate data integrity before model training.
- Support efficient data ingestion and transformations.
- Prevent temporal data leakage.
- Maintain compatibility with additional forecasting datasets through adapters.

Dataset-specific business rules must remain independent of the framework's reusable core.

## 13. Document Status

| Attribute               | Value                       |
| ----------------------- | --------------------------- |
| Version                 | 0.1.0                       |
| Status                  | Initial draft               |
| Project phase           | Data Understanding          |
| Dataset                 | M5 Forecasting              |
| Internal data contracts | Pending architecture design |

This document will evolve as the framework architecture, preprocessing strategies, and additional dataset integrations are defined.
