# Customer Churn & Revenue Retention Engine

 

![Python](https://shields.io)

![SQL](https://shields.io)

![Scikit-Learn](https://shields.io)

![Power BI](https://shields.io)

 

An end-to-end data science and revenue optimization pipeline designed to predict subscriber churn across **85,000+ users**, uncover behavioral churn drivers using **SHAP explainability**, validate targeted interventions via **A/B testing**, and allocate retention budgets based on **Customer Lifetime Value (CLV)**.

 

---

 

## Executive Summary & Business Impact

 

Acquiring a new telecom/SaaS subscriber costs 5x–7x more than retaining an existing one. Rather than applying blanket discounts across all at-risk users—which erodes profit margins—this engine aligns machine learning predictions with financial unit economics:

 

* **High Predictive Accuracy:** Achieved an **86% ROC-AUC** score using a Histogram-Based Gradient Boosting classifier trained on engineered RFM and support-friction features.

* **Actionable Segmentation:** Clustered 85,000+ subscribers into four distinct behavioral personas (*VIP Champions*, *Loyal Core*, *Dormant / Slipping*, and *At-Risk Low Value*) via K-Means.

* **Experimentation Validation:** Simulated a randomized controlled A/B test on high-risk subscribers (`Churn Probability >= 45%`), demonstrating a **~28% relative reduction in churn** (p < 0.001).

* **ROI-Driven Budget Allocation:** Prioritized retention spend exclusively on high-CLV, high-risk cohorts to maximize net revenue saved.

 

---

 

## System Architecture

 

```mermaid

flowchart TD

    subgraph DataLayer [1. Data Engineering & SQL Layer]

        A[(Billing Logs)] & B[(Usage Logs)] & C[(Support Logs)] & D[(Subscriber Profile)]

        A & B & C & D --> E[SQLite Warehouse]

        E --> F[SQL CTEs & Window Functions<br/>RFM Quintiles & Support Friction]

    end

 

    subgraph MLLayer [2. Machine Learning & Explainability]

        F --> G[StandardScaler & K-Means<br/>4 Behavioral Personas]

        F --> H[HistGradientBoosting Classifier<br/>86% ROC-AUC Churn Propensity]

        H --> I[SHAP TreeExplainer<br/>Global & Local Feature Attribution]

    end

 

    subgraph DecisionLayer [3. Revenue Optimization & BI]

        G & H --> J[CLV & Revenue at Risk Engine]

        J --> K[Simulated A/B Test Evaluation<br/>Chi-Square Significance & Lift]

        I & J & K --> L[Power BI Retention Dashboard<br/>Executive KPIs & Budget Matrix]

    end

```

 

---

 

## Key Analytical Insights

 

1. **Contract Structure & Payment Friction Dominate Churn:** SHAP feature attribution reveals that `contract_type` (Month-to-Month), `failed_payments`, and `recency_days` account for over **60% of predictive power**. Proactive payment-retry workflows and contract-upgrade incentives yield the highest retention leverage.

2. **Support Ticket Velocity Matters More Than Volume:** Engineering `tickets_per_month` (tickets normalized by tenure) isolated early-lifecycle onboarding failures that raw ticket counts missed.

3. **Targeted Incentives Protect Margins:** By gating high-cost offers (*VIP Concierge + 20% Discount*) strictly to subscribers with `CLV >= $800` and `Churn Probability >= 65%`, the strategy prevents over-subsidizing low-margin accounts.

 

---

 

## Repository Structure

 

```text

churn-retention-engine/

├── 1_generate_data.py          # Generates 85,000+ synthetic subscriber logs in SQLite

├── 2_sql_rfm_features.sql      # SQL CTEs & NTILE() window functions for RFM scoring

├── 3_ml_churn_shap.py          # K-Means clustering, Gradient Boosting model & SHAP

├── 4_ab_test_clv.py            # CLV math, A/B test hypothesis testing & CSV exports

├── requirements.txt            # Python dependencies

└── README.md                   # Project documentation

```

 

---

 

## Quickstart & Execution Guide

 

### 1. Clone & Install Dependencies

```bash

git clone https://github.com

cd churn-retention-engine

pip install -r requirements.txt

```

 

### 2. Run the End-to-End Pipeline

Execute the scripts sequentially to generate the database, engineer SQL features, train the ML model, and export Power BI datasets:

 

```bash

# Step 1: Build SQLite database with 85,000 subscribers

python 1_generate_data.py

 

# Step 2 & 3: Execute SQL RFM query, run K-Means, train model & compute SHAP

python 3_ml_churn_shap.py

 

# Step 4: Calculate CLV, evaluate A/B test & export Power BI CSVs

python 4_ab_test_clv.py

```
