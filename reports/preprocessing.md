# Preprocessing

---

## Steps Followed

The preprocessing pipeline follows a sequential set of rules for handling missing values, redundant columns, and feature creation. Each step ensures data quality and prepares the dataset for robust model training.

---

## Convert Ambiguous Values to NA or Any Business Appropriate Value

Ambiguous or placeholder entries (like `"?"`, `"unknown"`, or `-999`) are standardized by converting them into `NA` or replaced with domain-relevant defaults. This avoids misleading the model with noise or inconsistent encodings.

---

## Drop Columns with High Missing Value Count (Current Heuristic: >50%)

Columns with more than half their values missing contribute little to analysis and can distort model learning. Such columns are removed unless business context justifies their retention.

---

## Drop Columns with Zero Variance

Columns where all rows have the same value (zero variance) carry no predictive power. These are eliminated to reduce dataset dimensionality without losing information.

---

## Drop ID Columns

Identifiers like session IDs or user IDs are unique to each record and do not generalize. Dropping them prevents data leakage while keeping only meaningful behavioral attributes.

---

## Time Related Features Extracted

Timestamp-based features are broken down into interpretable components like hour, day, or month. This helps capture periodic behavior, seasonality, and user activity trends.

---

## Feature Engineering

New features are crafted by combining or transforming existing attributes. These engineered features aim to highlight hidden relationships and improve model interpretability.

---

## Convert Boolean To Numeric

Boolean flags are converted into numeric form (e.g., `True = 1`, `False = 0`) for compatibility with most machine learning algorithms. This ensures consistent input formats.

---

## Further Processing - Convert Minimal Representers to `OTHER`

Rare categorical values can add noise or overfit the model. Grouping infrequent categories into an `"OTHER"` bucket simplifies patterns while retaining useful signals.

---