# SmartCart Customer Clustering System 🛒📊

An end-to-end Machine Learning and Customer Segmentation system that categorizes retail shoppers into distinct behavioral groups. By analyzing demographic details, purchasing frequency, and product-specific spending, the system leverages dimensionality reduction and hierarchical/partition-based clustering algorithms to identify high-value customer profiles and optimize targeted marketing strategies.

---

## 🚀 Project Overview

Understanding customer behavior is crucial for retail success. The **SmartCart Customer Clustering System** processes raw customer transaction logs to uncover purchasing habits, demographic traits, and response rates.

Key highlights of the analysis:
*   **Feature Engineering:** Extracts customer age, tenure, total children, and consolidated spending profiles.
*   **Outlier Treatment & Standardization:** Cleans noise and standardizes the scale of diverse inputs.
*   **Dimensionality Reduction:** Compresses multi-dimensional data into 3 Principal Components (PCA) while preserving variance.
*   **Clustering Models:** Compares **K-Means** and **Agglomerative Hierarchical Clustering** using Elbow and Silhouette metrics to find the optimal customer groupings.

---

## 📁 Dataset Details (`smartcart_customers.csv`)

The dataset contains historical records of **2,240 customers** across the following dimensions:
*   **Demographics:** Year of birth, education level, marital status, income, children in household.
*   **Purchasing Behavior:** Recency (days since last purchase), number of deals/web/catalog/store purchases, web visits.
*   **Product Spending:** Consolidated spending on Wines, Fruits, Meat, Fish, Sweets, and Gold products.
*   **Campaign Response:** Complains registered and success of the marketing campaign (`Response`).

---

## 🛠️ Implementation Pipeline

```mermaid
graph TD
    A[Raw Data: smartcart_customers.csv] --> B[Data Preprocessing & Cleaning]
    B --> C[Feature Engineering: Age, Tenure, Total Children, Total Spending]
    C --> D[Outlier Removal: Age < 90, Income < $600k]
    D --> E[Categorical Encoding: One-Hot Encoding]
    E --> F[Standardization: StandardScaler]
    F --> G[Dimensionality Reduction: PCA 3D]
    G --> H[Optimal Cluster Evaluation: Elbow & Silhouette Score]
    H --> I[Clustering Algorithms: K-Means & Agglomerative]
    I --> J[Cluster Characterization & Marketing Insights]
```

### 1. Preprocessing & Feature Engineering
*   **Age Derivation:** Converted customer birth years to ages relative to the year 2000.
*   **Tenure Calculation:** Derived enrollment tenure (`Customer_Tenure_Days`) based on the latest registration date.
*   **Aggregation:** Consolidated product columns into `Total_Spending` and kid/teen columns into `Total_Children`.
*   **Classification:** Binned education levels into *Undergraduate*, *Graduate*, and *Postgraduate* status, and marital status into *Alone* or *Partner*.

### 2. Dimensionality Reduction (PCA)
To avoid the curse of dimensionality and visually display clusters, the features are projected into 3 dimensions using **Principal Component Analysis (PCA)**.

### 3. Determining Optimal Clusters ($K$)
*   **Elbow Method (WCSS):** Analyzes within-cluster sum of squares across $K = 1..10$.
*   **Silhouette Score:** Computes mean silhouette coefficient to measure cluster separation.
*   **Result:** Both methods indicate that **4 clusters** yield the most natural partition of the data.

### 4. Clustering Models
*   **K-Means:** Partitions observations into 4 spherical clusters.
*   **Agglomerative Clustering (Ward's Linkage):** Performs bottom-up hierarchical clustering, which provides more robust boundaries for retail datasets.

---

## 📈 Customer Segment Profiles (4 Clusters)

The system characterizes shoppers into four distinct personas:
1.  **High Income, High Spenders (VIPs):** Highly educated graduates/postgraduates with high income and low number of children. They drive the majority of store and catalog sales.
2.  **Low Income, Low Spenders (Budget Shoppers):** Often younger or single parents with multiple children. They shop primarily using deals and make frequent web visits.
3.  **Moderate Income, Value Shoppers:** Middle-aged customers with a partner and children. They show balanced spending across web and store channels.
4.  **Promotional/Deal Hunters:** Extremely active in responding to deals, with high recency scores and specific web purchasing behavior.

---

## 💻 Tech Stack & Dependencies

*   **Language:** Python 3.11+
*   **Data Wrangling:** `pandas`, `numpy`
*   **Visualization:** `matplotlib`, `seaborn`
*   **Machine Learning:** `scikit-learn`
*   **Knee Detection:** `kneed`
