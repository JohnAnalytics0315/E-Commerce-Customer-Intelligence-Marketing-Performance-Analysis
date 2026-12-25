# E-Commerce Customer Intelligence & Marketing Performance Analysis

End-to-end marketing analytics project using the **UCI Online Retail II** dataset (1M+ transactions, 5,800+ customers across 39 countries and territories). Demonstrates a full customer analytics pipeline — from raw transactional data to actionable segmentation, retention insights, and predictive modeling. The results are presented in a five-page Power BI dashboard.

![Overview page of the Power BI dashboard, showing £16.4M revenue, monthly sales, best-selling products, order times and the UK share of revenue](dashboard/screenshots/1-overview.jpg)

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Analyses](#analyses)
  - [1. RFM Segmentation & K-Means Clustering](#1-rfm-segmentation--k-means-clustering)
  - [2. Cohort Retention Analysis](#2-cohort-retention-analysis)
  - [3. Marketing Channel Attribution](#3-marketing-channel-attribution)
  - [4. Campaign A/B Test Analysis](#4-campaign-ab-test-analysis)
  - [5. Customer Lifetime Value (CLV) Prediction](#5-customer-lifetime-value-clv-prediction)
- [Key Findings](#key-findings)
- [Power BI Dashboard](#power-bi-dashboard)
- [Tech Stack](#tech-stack)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [License](#license)
- [Author](#author)

---

## Overview

This project tackles five core marketing analytics problems that businesses face daily:

- **Who are our best customers?** → RFM Segmentation + K-Means Clustering
- **Are we retaining customers over time?** → Cohort Retention Analysis
- **Which channels bring the most valuable customers?** → Channel Attribution
- **Does our campaign actually work?** → A/B Test with Statistical Rigor
- **How much will a customer spend in the future?** → CLV Prediction via Ridge Regression

Each analysis is self-contained with its own visualizations and interpretation, but together they form a complete customer intelligence framework.

## Dataset

| Detail | Value |
|:-------|:------|
| **Source** | [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) |
| **Records** | 1,067,371 transaction rows (1,044,848 after removing the overlap between sheets) |
| **Customers** | 5,839 unique (after cleaning) |
| **Period** | December 2009 – December 2011 |
| **Countries** | 39 countries and territories (plus "Unspecified" and "European Community") |
| **Business** | UK-based non-store online retailer (wholesale) |

**Columns:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, `Country`

> **Note:** The dataset does not include marketing channel or campaign data. `AcquisitionChannel` and `CampaignVariant` are engineered fields assigned per customer using realistic distributions to demonstrate attribution and A/B testing methodology. This is clearly documented in the notebook.

### Data Cleaning

- **Overlapping sheets:** the two Excel sheets both contain 1–9 December 2010. The 22,523 repeated rows are removed so those sales are counted once.
- **Cancellations:** each cancellation is netted against the customer's original purchase, which removes £733K (4.3%) of revenue that was later cancelled.
- **Non-product rows:** postage, fees, discounts and manual adjustments are excluded.
- **Missing customer IDs:** 235,287 rows without a customer ID are dropped, since they cannot be linked to a customer.

## Analyses

### 1. RFM Segmentation & K-Means Clustering

Computed **Recency**, **Frequency**, and **Monetary** value per customer, log-transformed and standardized the features, and applied K-Means clustering. The log transform keeps the largest customers in the analysis: the top 1% alone account for 31% of revenue. Used the Elbow Method and Silhouette Score to evaluate cluster quality.

**Output:** Four customer segments — Champions, Promising, At Risk, and Hibernating — each with distinct behavioral profiles and targeted marketing recommendations.

### 2. Cohort Retention Analysis

Grouped customers by their **first purchase month** and tracked the percentage returning in each subsequent month. Produced a retention heatmap and an average retention curve.

**Output:** Monthly cohort retention heatmap showing that the big drop comes straight after the first purchase. Only about 21% of customers buy again in Month 1, and the rate then stays fairly flat.

### 3. Marketing Channel Attribution

Analyzed five acquisition channels (Organic Search, Paid Social, Email, Direct, Referral) across four metrics: total revenue, revenue per customer, repeat purchase rate, and average order value.

**Output:** Four-panel attribution dashboard showing which channels deliver volume vs. long-term customer value.

### 4. Campaign A/B Test Analysis

Compared two campaign variants using:

- **Welch's t-test** (unequal variances)
- **Cohen's d** (effect size)
- **95% confidence interval** for the mean difference

**Output:** Complete statistical report with revenue distribution histograms and box plots, including a clear significant/not-significant verdict.

### 5. Customer Lifetime Value (CLV) Prediction

Split the dataset at January 2011, close to the midpoint. Used the first period to compute RFM features + Tenure + Average Order Value, then predicted the holdout period's actual revenue using **Ridge Regression** with 5-fold cross-validation. The model is compared with a baseline that uses past spend alone.

| Metric | Value |
|:-------|:------|
| Model | Ridge (α=10) |
| Features | Recency, Frequency, Monetary, Tenure, AvgOrderValue |
| Cross-validated R² | 0.598 ± 0.035 (revenue capped at the 99th percentile) |
| R² on uncapped revenue | 0.18 |
| Next-year revenue from the top 25% ranked by the model | 79.7% |
| Next-year revenue from the top 25% ranked by past spend | 79.3% |

**Output:** Baseline comparison, feature importance chart, actual vs. predicted scatter plot, and CLV tier summary (Low / Medium / High / VIP).

## Key Findings

| Analysis | Insight |
|:---------|:--------|
| **RFM Segmentation** | Champions are 20.2% of customers but generate 73.6% of revenue. At Risk customers (24.8%) have ordered about 4 times, but their last order was a median of 184 days ago. |
| **Cohort Retention** | Only about 21% of customers buy again in Month 1. 72.4% do place a second order eventually, after a median of 57 days, so shortening that gap is the clearest opportunity. |
| **Sales Timing** | September to December brings in 44.4% of annual revenue, and 78.9% of orders are placed between 10:00 and 15:59. |
| **Markets** | The UK brings in 83.5% of revenue. Orders from abroad are about twice the size, averaging £846 against £413 in the UK. |
| **Channel Attribution** | *Simulated data.* Channels were assigned at random, so differences between them are chance. This section demonstrates the method, not a budget conclusion. |
| **A/B Test** | *Simulated data.* No significant difference between variants (p = 0.53), as expected from random assignment. |
| **CLV Prediction** | Past spend is by far the strongest predictor, and ranking customers on it alone works as well as the regression model. The top 25% by predicted value generated 79.7% of next-year revenue. |

## Power BI Dashboard

The dashboard turns the notebook results into five pages. Every page can be filtered by country and customer segment. The simulated channel and A/B test results are left out, so everything shown comes from the real sales data.

| Page | What it answers |
|:-----|:----------------|
| **Overview** | How much was sold, when, and which products brought in the most |
| **Markets** | Which countries customers buy from, and how order sizes compare |
| **Customers** | How the four segments differ, and what to do for each one |
| **Retention** | How many customers come back, and how long the second order takes |
| **Next year** | Which customers are worth the most next, and who to win back first |

### Markets

![Markets page with a world map, a map of Europe and the average order by country](dashboard/screenshots/2-markets.jpg)

### Customers

![Customers page comparing each segment's share of customers with its share of revenue](dashboard/screenshots/3-customers.jpg)

### Retention

![Retention page showing the share of each customer group ordering again in the 12 months after their first order](dashboard/screenshots/4-retention.jpg)

### Next year

![Next year page showing revenue by predicted customer tier and a win-back list of At Risk customers](dashboard/screenshots/5-next-year.jpg)

## Tech Stack

| Category | Tools |
|:---------|:------|
| **Language** | Python 3 |
| **Data** | pandas, NumPy |
| **Machine Learning** | scikit-learn (KMeans, Ridge, StandardScaler, cross-validation) |
| **Statistics** | SciPy (Welch's t-test) |
| **Visualization** | Matplotlib, Seaborn |
| **Dashboard** | Power BI (PBIP project), DAX, Power Query |
| **Environment** | Jupyter Notebook |

## How to Run

### Notebook

1. **Clone the repository:**
   ```bash
   git clone https://github.com/JohnAnalytics0315/E-Commerce-Customer-Intelligence-Marketing-Performance-Analysis.git
   cd E-Commerce-Customer-Intelligence-Marketing-Performance-Analysis
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl
   ```

3. **Download the dataset:**

   Download `online_retail_II.xlsx` from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and place it in the same directory as the notebook.

4. **Run the notebook:**
   ```bash
   jupyter notebook ecommerce_marketing_analysis.ipynb
   ```

### Dashboard

You need [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) for Windows. The dashboard reads the prepared CSV files in `dashboard/data`, so you don't need to run the notebook first.

1. Open `dashboard/Marketing Dashboard.pbip`. The charts are empty the first time, because the loaded data isn't stored in the repository.
2. Go to **Home > Transform data > Edit parameters**.
3. Set `DataFolder` to the full path of the `dashboard\data` folder on your computer, with no `\` at the end.
4. Select **OK**, then **Refresh**.

---

## Project Structure

```
├── ecommerce_marketing_analysis.ipynb   # Full analysis notebook (39 cells)
├── online_retail_II.xlsx                # UCI Online Retail II dataset
├── dashboard/
│   ├── Marketing Dashboard.pbip         # Open this file in Power BI Desktop
│   ├── Marketing Dashboard.Report/      # Pages and visuals
│   ├── Marketing Dashboard.SemanticModel/  # Tables, relationships and measures
│   ├── data/                            # Prepared CSV files used by the dashboard
│   ├── mockups/                         # Design drafts
│   └── screenshots/                     # Dashboard pictures used in this README
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE). The dataset belongs to its original authors and is cited below.

## Author

**Arjohn Calig-onan**
- GitHub: [@JohnAnalytics0315](https://github.com/JohnAnalytics0315)

---

*Dataset citation: Daqing Chen (2019). Online Retail II. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D*
