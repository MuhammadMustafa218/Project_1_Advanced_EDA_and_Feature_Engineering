# Project 1: Advanced EDA & Feature Engineering

**DecodeLabs Data Science Industrial Training Kit — Batch 2026**

A full exploratory data analysis and feature engineering pipeline built on an e-commerce orders dataset. The notebook takes raw, messy order data and turns it into two clean, analysis-ready outputs — a human-readable version and a fully encoded, ML-ready version.

## Pipeline Overview

```
Input (missing values, outliers) → Process (encoding, feature engineering, multicollinearity) → Output (clean dataset + report)
```

**Dataset:** `Dataset_for_Data_Analytics.xlsx` — 1,200 e-commerce orders, 14 columns

## What the Notebook Does

### Step 0 — Load Data
Uploads and loads the raw Excel dataset (Google Colab file upload flow).

### Step 1 — Exploratory Data Analysis
- Inspects data types and structure
- Builds a missing-value report (count + percentage per column)
- Generates a numeric summary (`describe()`)
- Sanity-checks that `TotalPrice` is internally consistent with `Quantity × UnitPrice`
- Visualizes missingness by column (bar chart)

### Step 2 — Missing Data Handling
- `CouponCode` is missing in ~25.75% of rows, which exceeds the 20% threshold for simple imputation
- Trains a `KNeighborsClassifier` (k=5) on rows with a known `CouponCode`, using `Product`, `PaymentMethod`, `OrderStatus`, `ReferralSource`, `Quantity`, `UnitPrice`, and `TotalPrice` as predictors
- Uses the trained model to estimate the missing `CouponCode` values
- Notes the business-logic alternative (missing likely means "no coupon"), but keeps the KNN-imputed version to meet the assignment's statistical-imputation requirement

### Step 3 — Outlier Detection & Treatment (IQR Method)
- Applies the IQR method to `Quantity`, `UnitPrice`, `ItemsInCart`, and `TotalPrice`
- Winsorizes (clips) outliers to their IQR bounds instead of dropping rows, preserving the full dataset
- Recomputes `TotalPrice` after clipping so it stays internally consistent
- Visualizes before/after effects with boxplots

### Step 4 — Feature Engineering
Seven new predictive features are engineered:
1. **OrderMonth / OrderDayOfWeek / IsWeekend** — date-derived seasonality signals
2. **HasCoupon** — whether the original record had a coupon before imputation
3. **AvgItemPrice** — price per item in the cart (basket density)
4. **CustomerOrderCount** — repeat-customer frequency signal
5. **PriceTier** — UnitPrice binned into Low / Mid / High tiers

### Step 5 — Categorical Encoding
One-hot encodes all categorical columns (`Product`, `PaymentMethod`, `OrderStatus`, `CouponCode`, `ReferralSource`, `PriceTier`) to avoid implying false ordinal relationships.

### Step 6 — Multicollinearity Check
- Computes a full correlation matrix and visualizes it as a heatmap
- Flags feature pairs with |correlation| > 0.80
- Automatically drops the weaker-correlated-with-target column from each redundant pair

### Step 7 — Save Outputs
Produces two deliverables:
- `Cleaned_Dataset_Human_Readable.xlsx` — cleaned data with readable category labels
- `Cleaned_Dataset_ML_Ready.xlsx` — one-hot encoded, collinearity-pruned, ready for modeling

Plus three charts saved to `/charts`:
- `01_missing_values.png`
- `02_outlier_treatment.png`
- `03_correlation_heatmap.png`

## Tech Stack
- Python 3
- pandas, numpy
- scikit-learn (`KNeighborsClassifier`, `LabelEncoder`)
- matplotlib

## Environment
Built and run in Google Colab (uses `google.colab.files` for upload/download).

## Repository Structure
```
├── Project1_EDA_Feature_Engineering.ipynb   # Main notebook
├── charts/                                  # Generated visualizations
│   ├── 01_missing_values.png
│   ├── 02_outlier_treatment.png
│   └── 03_correlation_heatmap.png
├── Cleaned_Dataset_Human_Readable.xlsx      # Output: readable cleaned data
├── Cleaned_Dataset_ML_Ready.xlsx            # Output: encoded, ML-ready data
└── README.md
```

## How to Run
1. Open the notebook in Google Colab (or a local Jupyter environment, removing the `google.colab.files` upload/download cells)
2. Upload `Dataset_for_Data_Analytics.xlsx` when prompted
3. Run all cells top to bottom
4. Retrieve the two cleaned Excel files and the chart images from the `charts/` folder
