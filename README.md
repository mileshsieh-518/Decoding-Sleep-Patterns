[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mileshsieh-518/Decoding-Sleep-Patterns/blob/main/notebooks/sleep_quality_analysis.ipynb)
# Decoding Sleep Patterns: A Comparative Analysis of Ensemble Learning vs. Linear Models

## 📄 Project Overview
This project analyzes the "Sleep Health and Lifestyle Dataset" to predict sleep quality based on physiological and lifestyle metrics. We compared traditional Linear Models (Linear Regression, Lasso, Ridge) against Ensemble Learning methods (Random Forest, Gradient Boosting).

[cite_start]Our results demonstrate that **Gradient Boosting Regressors** outperformed linear baselines by 7.4% in $R^2$ accuracy, highlighting that non-linear interactions between stress levels and activity are more predictive of sleep quality than physiological metrics in isolation[cite: 7, 10, 11].

## 👥 Contributors
* [cite_start]**Damian, Alfonso, Garrett, Miles, and Liam** [cite: 5]
* [cite_start]**Course:** IT 166: Python for Science and Data (Fall 2025) [cite: 1, 6]

## 🛠️ Methodology & Approach
[cite_start]We implemented a rigorous 4-layer machine learning pipeline[cite: 289]:

1.  **Data Pre-processing & Feature Engineering:**
    * [cite_start]**Mean Arterial Pressure (MAP):** Converted raw blood pressure strings (e.g., "120/80") into a continuous numerical metric using the formula: $MAP = \frac{(2 \times diastolic + systolic)}{3}$[cite: 266, 270].
    * [cite_start]**One-Hot Encoding:** Transformed categorical variables (Occupation, Gender) to avoid false algebraic hierarchies[cite: 277].
    * [cite_start]**Standardization:** Applied `StandardScaler` to normalize feature magnitudes[cite: 291].

2.  **Model Selection:**
    * [cite_start]**Linear Baselines:** Linear Regression, Lasso (L1), Ridge (L2)[cite: 297, 298].
    * [cite_start]**Non-linear Ensemble Methods:** Random Forest, Gradient Boosting[cite: 302].

3.  **Validation:**
    * [cite_start]Used **6-Fold Cross-Validation** and `GridSearchCV` for hyperparameter tuning to ensure robustness and minimize overfitting[cite: 306, 308].

## 📊 Key Results
Gradient Boosting achieved the highest performance. [cite_start]The dominance of tree-based models suggests that lifestyle factors interact in complex, non-linear ways (e.g., high stress negating the benefits of exercise)[cite: 379, 384].

| Model | R-squared Score | RMSE | MAE |
|-------|-----------------|------|-----|
| **Gradient Boosting** | **0.9843** | **0.14** | **0.04** |
| Random Forest | 0.9820 | 0.15 | 0.05 |
| Lasso Regression | 0.9231 | 0.32 | 0.22 |
| Ridge Regression | 0.9194 | 0.33 | 0.22 |
| Linear Regression | 0.9158 | 0.34 | 0.22 |
[cite_start]*[Source: Report Table 3]* [cite: 344]

## 🔍 Feature Importance
[cite_start]Our analysis identified **Sleep Duration** and **Stress Level** as the primary predictors of sleep quality[cite: 372]. [cite_start]Physiological metrics like Heart Rate and Daily Steps were less predictive on their own, serving mostly as interaction variables[cite: 374].

## 🚀 Technologies Used
* Python
* Scikit-learn (Pipeline, GridSearchCV, Regressors)
* Pandas & NumPy
* Matplotlib & Seaborn (Heatmaps, Bar charts)

## 🔧 Installation & Usage
1. Clone the repo
   ```sh
   git clone [https://github.com/YOUR_USERNAME/Decoding-Sleep-Patterns.git](https://github.com/YOUR_USERNAME/Decoding-Sleep-Patterns.git)