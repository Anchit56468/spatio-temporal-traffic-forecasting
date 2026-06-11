# Spatio-Temporal Traffic Demand Forecasting Engine

## Overview

This repository contains a machine learning pipeline built to predict highly localized urban traffic demand using spatio-temporal data. The project was originally engineered during the **[Insert Hackathon Name]**, where the baseline architecture achieved an **89.56% R² score** on the hidden evaluation server.

## The Code Included: Feature Engineering Ablation Study

The notebook included in this repository features an advanced experimental iteration of the model.

In an attempt to push the model's accuracy further, I engineered a **24-hour historical lookback feature** (`yesterdays_traffic`) to serve as a predictive baseline anchor.

**The Result:**

- **Local Validation:** The feature was highly successful locally, driving the Out-of-Fold RMSE down to an incredibly tight **0.0128**.
- **Production Reality:** During deployment on the hidden Test Set (Day 49), this iteration suffered a drop to **85.12%**.

**Conclusion:**
This iteration serves as a documented case study in **Covariate Shift and Overfitting**. The model became over-reliant on the engineered historical blueprint and failed to generalize to live meteorological and temporal changes. For the final hackathon submission, this feature was successfully purged to restore the generalized 89.56% architecture.

## Tech Stack
* **Algorithm:** LightGBM Regressor (Leaf-wise Gradient Boosting)
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization (EDA & Diagnostics):** Matplotlib, Seaborn
* **Validation Strategy:** TimeSeriesSplit & K-Fold Ensembling
* **Feature Engineering:** Cyclical Sine/Cosine wave encoding, Spatial Target Encoding.
