# supply-chain-demand-forecasting
## FINAL DEMAND AND CUSTOMER COMPARISON

In this project, product demand was forecasted across three different time horizons:

- **Daily:** Demand for the next day
- **Weekly:** Demand for the next week
- **Monthly:** Demand for the next month

The main objective is to estimate the expected future sales quantity for each product and rank products according to their expected demand.

During the modeling process, a **Train / Validation / Test** split was used while preserving the chronological order of the data, and no random split was applied. In addition, leakage checks were performed during feature engineering to prevent future information from leaking into the model.

### Final Selected Models

| Forecast Horizon | Selected Model | Test MAE | Test RMSE |
|---|---|---:|---:|
| Daily | LightGBM | 0.9885 | 4.7680 |
| Weekly | Naive | 6.2451 | 35.5673 |
| Monthly | Random Forest | 40.02 | 172.88 |

### Daily Forecasting

For daily forecasting, different regression models were compared after performing leakage checks and feature engineering.

In the final validation comparison:

- LightGBM: **MAE 1.097**
- HGB: **MAE 1.125**
- XGBoost: **MAE 1.159**

Therefore, **LightGBM** was selected as the final daily forecasting model and retrained on the combined Train + Validation data before being evaluated on the test set.

**Final Daily Test Performance:**
- MAE: **0.9885**
- RMSE: **4.7680**

### Weekly Forecasting

For weekly forecasting, historical weekly sales information, rolling statistics, price, discount, and calendar features were used.

Although XGBoost, LightGBM, and HGB achieved strong results during validation, the final test evaluation showed that the ML models **did not outperform the Naive baseline**.

Therefore, instead of using a more complex model, the following approach was selected for weekly forecasting:

**Naive model → Uses the current week's demand as the forecast for the following week.**

**Final Weekly Test Performance:**
- MAE: **6.2451**
- RMSE: **35.5673**

### Monthly Forecasting

A more pronounced issue was observed in monthly forecasting compared with the other horizons.

The distributions of the monthly target and `current_month_demand` did not exhibit the same behavior across the Train, Validation, and Test periods. In particular, the monthly demand values showed **high variance, right skewness, and distributional differences across periods**.

Therefore, rather than selecting a model based solely on the result of a single model, the monthly forecasting process was carried out as follows:

1. The monthly target distributions were examined separately for the Train, Validation, and Test periods.
2. The `current_month_demand` distributions were also checked across the three periods.
3. Based on the assumption that predictions are made after the current month has been completed, `current_month_demand` was considered available as a feature.
4. The Naive baseline was recalculated.
5. Random Forest, HGB, XGBoost, and LightGBM were compared.
6. Hyperparameter tuning was applied to the different models.
7. A final validation comparison was performed.

> **Note:** Despite being the best-performing model on validation (MAE 10.90), the final Random Forest model's test performance (MAE 40.02) was substantially worse — consistent with the train/validation/test distribution shift identified during the monthly investigation. This highlights that the monthly model's validation performance may not generalize reliably to future periods, and should be interpreted with caution.


Final validation results:

| Model | MAE | RMSE |
|---|---:|---:|
| **Random Forest (tuned)** | **10.9041** | **24.2337** |
| Naive | 11.1746 | 33.2309 |
| LightGBM (tuned) | 12.3871 | 28.4187 |
| XGBoost (tuned) | 12.7632 | 30.6421 |
| HGB (tuned) | 12.9319 | 29.1215 |

Based on these results, **Random Forest** was selected as the best-performing model for monthly forecasting during the validation stage.

The final model will be retrained using the combined Train + Validation data and evaluated on the test set only once.

### Final Approach

Rather than using the same model for every forecast horizon, a model appropriate to the data characteristics of each time horizon was selected:

**Daily → LightGBM**  
**Weekly → Naive**  
**Monthly → Random Forest**

## Best Customer Prediction PART

### Objective
In addition to product-level demand forecasting, a customer-level model was
built to identify the "best customers" — those most likely to be both
frequent buyers and high spenders in the following month. A combined
**customer value score** (0.5 × normalized monthly spend + 0.5 × normalized
monthly order count) was used as the prediction target, following the same
leakage-safe methodology as the demand models (chronological
Train/Validation/Test split, `shift(-1)` for the target, no future
information in lag/rolling features).

### Model Selection
Naive, Random Forest, HistGradientBoosting, XGBoost, and LightGBM were
compared on validation data. All tree-based models outperformed the Naive
baseline on RMSE, unlike in the weekly/monthly demand models. **XGBoost**
was selected as the final model based on a balance of MAE and RMSE.

**Final Test Performance:**

| Model | MAE | RMSE |
|---|---:|---:|
| Naive | 0.0355 | 0.0875 |
| **XGBoost (tuned)** | 0.0368 | **0.0621** |

XGBoost was preferred over Naive despite a marginally higher MAE, because
RMSE — which better reflects the ability to catch large swings in customer
behavior — improved by ~29%. For a ranking/targeting use case, capturing
large positive or negative changes in customer value matters more than
minimizing average error on typical, low-activity customers.

### Key Finding: Class Imbalance in Customer Activity
Analysis of the test set revealed that **90.3% of customer-month rows have
a true value of zero** — i.e., in most months, most customers make no
purchase at all. This sparsity has two consequences:

1. The regression model tends to predict small positive values even for
   customers with no actual activity, since this minimizes average error
   under a heavily zero-inflated target.
2. Feature importance shows the model relies heavily on long-term average
   behavior (`score_mean12` + `score_mean6` ≈ 49% of total importance).
   As a result, customers who were historically strong but became inactive
   toward the end of the observed period tend to be **overestimated**,
   while recently active customers with shorter history may be
   **underweighted**.

This was confirmed directly: averaging predictions across all 5 test
months, 14 of the top 20 predicted customers had an actual average score
of 0.000 despite being observed in all 5 months — indicating the model is
picking up historical strength rather than current activity in these cases.

The goal of this approach is not to select the most complex model, but to use the model that provides a meaningful improvement over the baseline for each horizon or demonstrates more reliable test performance.

> **Important:** The test set should not be used for model selection. The test set is used only to report the performance of the final model on previously unseen data.
