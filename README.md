# AI-Based Fatigue Strength Prediction for Steel Components

Predicting the fatigue strength of steel components using Machine Learning to provide a fast and cost-effective alternative to conventional durability testing.

## Overview

Fatigue testing of steel components is expensive and time-consuming. This project uses a Random Forest Regression model to predict the fatigue strength of steel from its metallurgical and processing properties. The model achieves near physical-test accuracy, enabling rapid and data-driven material performance estimation.

---

## Dataset

This project uses the **Steel Fatigue Strength Prediction** dataset from Kaggle:

🔗 https://www.kaggle.com/datasets/chaozhuang/steel-fatigue-strength-prediction

### Dataset Information

- **Samples:** 437
- **Features:** 26 metallurgical and process parameters
- **Target Variable:** Fatigue Strength

The dataset includes:

### Chemical Composition
- Carbon (C)
- Silicon (Si)
- Manganese (Mn)
- Phosphorus (P)
- Sulfur (S)
- Nickel (Ni)
- Chromium (Cr)
- Copper (Cu)
- Molybdenum (Mo)

### Heat Treatment Parameters
- Normalizing Temperature (NT)
- Through Hardening Temperature (THT)
- Through Hardening Time (THt)
- Cooling Rate (THQCr)
- Carburization Temperature (CT)
- Carburization Time (Ct)
- Diffusion Temperature (DT)
- Diffusion Time (Dt)
- Quenching Media Temperature (QmT)
- Tempering Temperature (TT)
- Tempering Time (Tt)
- Cooling Rate for Tempering (TCr)

### Material Characteristics
- Reduction Ratio
- Inclusion Parameters (dA, dB, dC)
- Mechanical Properties

### Target
- Fatigue Strength

---

## Project Workflow

1. Load dataset
2. Perform exploratory data analysis
3. Remove unnecessary columns
4. Split data into training and testing sets (80:20)
5. Standardize features using StandardScaler
6. Train a Random Forest Regressor
7. Evaluate model performance
8. Analyze feature importance
9. Save trained model using Joblib
10. Predict fatigue strength for unseen samples

---

## Model

### Random Forest Regressor

```python
RandomForestRegressor(
    n_estimators=200,
    random_state=42
)
