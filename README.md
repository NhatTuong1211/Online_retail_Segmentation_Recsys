# E-Commerce Revenue, Returns & Customer Analytics (Online Retail)

End-to-end exploratory data analysis, revenue/return decomposition, RFM customer segmentation, and market basket analysis on **541,909 UK e-commerce transactions** (UCI Online Retail dataset, Dec 2010 -- Dec 2011).

## My Role & Contributions
- **Team Size:** 3 (Data Mining Course Project, Saigon University)
- **My Responsibilities:**
  - **Data Auditing & Preprocessing (`code/EDA.ipynb`, `code/Preprocessing.ipynb`):** Audited missing values (24.93% null `CustomerID`), canceled invoices (`'C'`), negative quantities/prices, and duplicate rows; engineered calendar and revenue features.
  - **Revenue & Returns Deep-Dive (`code/RQ1.ipynb`):** Separated Gross Revenue, Returns, and Net Revenue; analyzed seasonality, B2B weekday/hourly patterns, and return-value concentration by price tier.
  - **Post-Course Code Refactoring:** Added filtering for non-product accounting/shipping codes (`POST`, `DOT`, `M`, `BANK CHARGES`, `AMAZON FEE`, etc.), excluded paired accidental mega-orders (`Quantity >= 74215`), and fixed the RFM cluster revenue-share calculation in `code/RQ2.ipynb` to aggregate on raw £ `Monetary` values rather than log-transformed values.
- **Team Collaboration:** Collaborated with teammates on RFM + K-Means clustering (`code/RQ2.ipynb`) and Apriori association rule mining (`code/RQ3.ipynb`).

## Dataset
- **Source:** [UCI Machine Learning Repository -- Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (Chen et al., 2012)
- **Raw Scale:** 541,909 rows $\times$ 8 columns across 37 countries (01/12/2010 -- 09/12/2011).
- **Cleaned Customer-Identified Scale:** 392,692 transactions across 4,338 customers and 18,532 invoices.
- *Note:* Raw `.xlsx` and generated `.csv` files are excluded via `.gitignore`. Download `Online Retail.xlsx` into `code/` before running `code/Preprocessing.ipynb`.

## Key Findings
- **Revenue & Returns (Identified Customers):** Gross Revenue reached **£8.89M**, with **£608.7K (6.85%)** lost to returns, yielding **£8.28M Net Revenue**.
- **B2B Wholesale Behavior:** Zero orders occur on Saturdays and transaction volume peaks on Thursdays between **10:00--15:00** (peaking at 12:00), reflecting wholesale B2B purchasing habits.
- **High-Price Return Risk:** Products priced `>£20` account for only 0.29% of line items (2.37% of gross revenue) but exhibit a **~67% return-value rate**.
- **Customer Segmentation (RFM + K-Means):** Segmented 4,338 customers into 4 behavioral clusters (`k=4`, Silhouette `0.42`) to prioritize VIP retention and churn win-back.
- **Market Basket Analysis (Apriori):** Extracted **31 strong association rules** (`min_support=0.02`, `confidence >= 0.70`, Lift up to **18.40** for the Regency Teacup & Saucer set).

## Repository Structure
```text
.
├── code/
│   ├── EDA.ipynb              # Initial data exploration & quality audit
│   ├── Preprocessing.ipynb    # Cleaning, non-product filtering & feature engineering
│   ├── RQ1.ipynb              # Gross/Returns/Net revenue & temporal/price-tier analysis
│   ├── RQ2.ipynb              # RFM feature engineering & K-Means clustering
│   ├── RQ3.ipynb              # Market basket analysis with Apriori (mlxtend)
│   └── data_summary.txt       # Summary statistics snapshot
├── reports
│   ├──BÁO CÁO HỌC PHẦN 26-12.pdf # Course technical report
│   ├── Slide - BÁO CÁO HỌC PHẦN.pdf
└── README.md
```

## Quick Start
1. Download `Online Retail.xlsx` from UCI and place it inside `code/`.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn mlxtend squarify openpyxl
   ```
3. Run the notebooks in order: `EDA.ipynb` $\rightarrow$ `Preprocessing.ipynb` $\rightarrow$ `RQ1.ipynb` / `RQ2.ipynb` / `RQ3.ipynb`.
