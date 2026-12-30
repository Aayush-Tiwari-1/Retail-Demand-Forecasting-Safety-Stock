# Retail Demand Forecasting & Safety Stock Optimization

A large-scale retail demand forecasting and inventory planning pipeline built on **913,000 daily sales records** across **10 stores and 50 SKUs (2013–2017)**. The project benchmarks five regression models using engineered temporal and rolling demand features, then translates store-item demand volatility into actionable **95% service-level Safety Stock** policies.

## Key Highlights

* **Large-Scale Retail Granularity:** Processed 913,000 daily observations across 500 unique Store × Item series with zero missing values or duplicates.
* **Feature Engineering:** Built calendar (`year`, `month`, `day`, `dayofweek`) and short-term momentum features (`lag_1`, `rolling_7`), with `rolling_7` (92.95%) and `dayofweek` (6.68%) driving over **99.6%** of Random Forest predictive power.
* **Model Performance:** Random Forest outperformed linear baselines by reducing **MAE by 9.34%** (`7.04 → 6.38`) and **RMSE by 9.59%** (`9.15 → 8.27`).
* **Operations Translation:** Computed SKU-level safety stock buffers per store assuming a **7-day lead time** and **95% cycle service level (`Z = 1.645`)**, exporting ready-to-use planning tables (`inventory_recommendations.csv`).

---

## Dataset Summary

| Attribute | Details |
|---|---|
| **Records** | 913,000 daily rows (`train.csv`) |
| **Granularity** | 10 Stores × 50 Items (500 SKU-Store series) |
| **Sales Stats** | Mean: `52.25` · Median: `47.0` · Std: `28.80` · Range: `0–231` |
| **Data Quality** | 0 missing values · 0 duplicate rows |

---

## Model Benchmarking (80/20 Holdout Split)

| Model | MAE | RMSE | Improvement vs. Linear (MAE) |
|---|---:|---:|---:|
| Linear Regression | 7.0399 | 9.1463 | Baseline |
| Ridge Regression (`alpha=1.0`) | 7.0399 | 9.1463 | 0.00% |
| Lasso Regression (`alpha=0.01`) | 7.0399 | 9.1466 | 0.00% |
| Decision Tree (`max_depth=8`) | 6.5177 | 8.4789 | -7.42% |
| **Random Forest (`n_estimators=20`, `max_depth=10`)** | **6.3823** | **8.2694** | **-9.34%** |

---

## Top Feature Importances (Random Forest)

| Rank | Feature | Importance |
|---:|---|---:|
| 1 | `rolling_7` (7-day rolling mean) | 92.95% |
| 2 | `dayofweek` (weekly demand cycle) | 6.68% |
| 3 | `month` (seasonal demand cycle) | 0.18% |
| 4 | `day` | 0.14% |
| 5 | `lag_1` (prior-day sales) | 0.04% |

---

## Inventory Strategy: Safety Stock Calculation

To connect forecasting directly to supply chain execution, safety stock was calculated for every `(store, item)` pair at a **95% service level (`Z = 1.645`)** and **7-day replenishment lead time**:

```text
Safety Stock = Z × σ_daily_sales × √(Lead Time)
