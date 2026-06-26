# Telco Customer Churn: Prediction & Segmentation (with Random Forest & XGBoost)

An end-to-end Machine Learning project that explores factors behind customer churn in a telecommunications dataset, builds predictive classifiers using **Random Forest** and **XGBoost**, and segments customers using **K-Means Clustering** to deliver actionable business retention strategies.

---

## Repository Structure

- **[customer_churn.ipynb](customer_churn.ipynb)**: Main Jupyter notebook containing data cleaning, exploratory data analysis (EDA), predictive modeling (Random Forest & XGBoost), and clustering.
- **[requirements.txt](requirements.txt)**: List of dependencies required to run the notebook.
- **`Telco_customer_churn.xlsx`**: Raw source dataset containing customer details (demographics, services, payment, and churn flags).

---

## Getting Started

### Prerequisites

Install the dependencies in your virtual environment:

```bash
pip install -r requirements.txt
```

### Execution

1. Make sure `Telco_customer_churn.xlsx` is located in the `kuni` folder.
2. Launch Jupyter Notebook or VS Code and run the notebook cells sequentially:
   ```bash
   jupyter notebook customer_churn.ipynb
   ```

---

## 📊 Dataset & Pipeline Overview

The dataset contains **7,043 customers** with **33 features**, including customer demographics, services subscribed, billing details, and churn details.

```mermaid
graph TD
    A[Raw Dataset] --> B[Data Cleaning & Prep]
    B --> C[Exploratory Data Analysis]
    C --> D[One-Hot Encoding & Train-Test Split]
    D --> E[Random Forest Classifier]
    D --> F[XGBoost Classifier]
    E --> G[Hyperparameter Tuning & Feature Selection]
    F --> G
    G --> H[Probability Inference & Scaling]
    H --> I[K-Means Customer Segmentation]
    I --> J[Strategic Business Recommendations]
```

### Key Data Cleaning Steps

- **Type Conversion**: Converted `Total Charges` from string (`object`) to numeric (`float64`).
- **Handling Missing Values**: Replaced 11 null values in `Total Charges` with `0` (since their tenure was 0 months).
- **Feature Dropping**: Removed administrative or target leakage features: `Count`, `CustomerID`, `Country`, `State`, `Zip Code`, `Latitude`, `Longitude`, `Lat Long`, `Churn Label`, `Churn Score`, `Churn Reason`, `CLTV`, and `City`.

---

## Exploratory Data Analysis (EDA) Insights

- **Tenure**: Churn is heavily concentrated in the early months. The average tenure of churned customers is **17.98 months** compared to **37.57 months** for retained customers.
- **Contract Type**: Month-to-month contracts have a **42.71%** churn rate, whereas one-year (**11.27%**) and two-year (**2.83%**) contracts have substantially lower churn.
- **Internet Service**: Customers using **Fiber Optic** internet exhibit higher churn proportions compared to DSL or no internet users.
- **Payment Method**: Payment via **Electronic Check** is strongly correlated with churn, while auto-pay methods (Credit Card/Bank Transfer) show excellent retention.
- **Tech Support**: The absence of Technical Support is strongly associated with higher churn rates, indicating support acts as a protective factor.

---

## 🤖 Model Performance Comparison

To address class imbalance (more non-churners than churners), we compared multiple iterations of Random Forest and XGBoost models. The models were evaluated on a 20% test split (1,409 customers) with a focus on maximizing **Recall** for the churn class (Class 1) to capture as many at-risk customers as possible.

| Model / Configuration | Accuracy | Churn Class (1) Precision | Churn Class (1) Recall | Churn Class (1) F1-Score | Key Notes & Hyperparameters |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Baseline Random Forest** | 78.57% | 66.00% | 51.00% | 58.00% | `n_estimators=100`, default weights. Low recall. |
| **Class-Balanced Random Forest** | **78.85%** | 61.00% | 69.00% | 65.00% | `class_weight='balanced'`. Solid boost to recall. |
| **Tuned Random Forest** | 76.58% | 56.00% | **79.00%** | **66.00%** | `n_estimators=300`, `max_depth=10`, `class_weight='balanced'`. |
| **Feature-Selected Random Forest** | 77.00% | 56.00% | 78.00% | 65.00% | Compacted version dropping least important features (`Phone Service`, `Multiple Lines`). |
| **Baseline XGBoost** | **78.85%** | 65.00% | 54.00% | 59.00% | Default parameters. High precision but lower recall. |
| **Balanced XGBoost** | 75.87% | 56.00% | 69.00% | 62.00% | `scale_pos_weight=2.8353`. Balanced recall. |
| **Feature-Selected XGBoost** | 76.72% | 57.00% | 70.00% | 63.00% | Compacted version with dropped features. ROC AUC of **0.8378**. |

> [!NOTE]
> The final tuned Random Forest model (`n_estimators=300`, `max_depth=10`, `class_weight='balanced'`) achieved the highest recall of **79.00%** on the test set, while the feature-selected balanced XGBoost model offered a strong combination of **70.00% recall** and **76.72% accuracy** with an ROC AUC score of **0.8378**.

---

## 👥 Customer Segmentation (K-Means)

Using features like `Tenure Months`, `Monthly Charges`, `Total Charges`, and the predicted churn probabilities, we segmented the customer base into 3 distinct clusters using K-Means:

1. **Budget and Loyal**: Low monthly charges, moderate-to-high tenure, and extremely low churn probability.
2. **High Risk Churn**: Moderate-to-high monthly charges, low tenure, and high churn probability.
3. **Premium and Loyal**: High monthly charges, high tenure, and low churn probability.

---

## 📈 Strategic Business Recommendations

- **Targeted Retention for High-Risk Churn (Cluster 1)**: Offer contract conversion incentives (e.g., transition from Month-to-Month to a discounted 1-year contract) and free tech support trials.
- **Auto-Pay Migration**: Incentivize customers using paper billing or Electronic Check to switch to auto-pay (Credit Card or Bank Transfer) with one-time bill credits.
- **Fiber Optic Support**: Investigate and resolve service quality or pricing issues with Fiber Optic subscriptions, as they exhibit disproportionately high churn.
