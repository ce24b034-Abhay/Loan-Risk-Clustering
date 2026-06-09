# Credit Risk & Loan Default Customer Segmentation

An end-to-end unsupervised machine learning project designed to segment banking customers based on their financial risk profiles. By identifying distinct risk categories, financial institutions can optimize credit approval workflows, minimize default rates, and personalize loan terms.

---

## 📊 Business Problem: Why Banks Care

For retail banks and financial institutions, extending credit is an inherently risky venture. Managing **Non-Performing Assets (NPAs)** and minimizing credit defaults are vital to maintaining financial stability and profitability. 

Traditional credit scoring systems often rely heavily on static, linear metrics. By leveraging data-driven **Customer Segmentation (Clustering)**, banks can:
* **Proactively Mitigate Risk:** Identify high-risk borrower segments before defaults happen.
* **Optimize Capital Allocation:** Adjust interest rates and credit limits dynamically based on cluster risk profiles.
* **Enhance Customer Retention:** Tailor loan products and repayment structures to low-risk, high-value segments.

---

## 🛠️ The Tech Stack

* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / VS Code

---

## 🚀 Data Science Workflow & Approach

### 1. Data Cleaning & Preprocessing
* Handled missing values and treated extreme outliers in financial metrics (e.g., income, existing debt) to prevent skewing cluster centers.
* Standardized features using `StandardScaler` to ensure that features with larger scales did not disproportionately dominate the distance metrics.

### 2. Exploratory Data Analysis (EDA)
* Analyzed data distributions, correlation matrices, and variance inflation factors to understand underlying relationships between financial variables.
* Identified strong predictors of risk through multi-variable visual profiling using Seaborn.

### 3. Machine Learning Framework (Clustering)
* Utilized the **K-Means Clustering** algorithm to partition customers into distinct risk profiles.
* Applied the **Elbow Method** and verified with **Silhouette Scores** to mathematically determine the optimal number of clusters ($K$).

### 4. Cluster Profiling & Insights
* Segmented the borrower pool into distinct strategic buckets: e.g., *High Income / Low Risk*, *Low Income / High Debt (Critical Risk)*, and *Moderate Income / Stable Hand*.
* Derived actionable operational insights for each customer persona to guide risk underwriting teams.

---

## 📈 Key Insights & Results
* **Cluster 0 (High Risk):** Characterized by high debt-to-income ratios and frequent late payments. Recommended strategy: Implement stricter collateral requirements or lower credit ceilings.
* **Cluster 1 (Low Risk):** High-income individuals with steady repayment histories. Recommended strategy: Cross-sell premium financial products and offer competitive lower interest rates.

---
