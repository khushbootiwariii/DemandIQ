# DemandIQ: AI-Powered Demand Forecasting & Business Analytics

**Author:** Khushboo Tiwari  
**Program:** IBM SkillsBuild Data Analytics with AI Academic Internship Program  
**Conducted by:** BharatCares in association with AICTE

---

## 📌 Project Overview

Retail businesses lose money when they stock too little (lost sales) or too much (blocked cash and waste). **DemandIQ** is an end-to-end data analytics project that turns raw retail transactions into decisions: what sells, who buys, how much will sell next, and how much stock to hold.

The whole workflow is implemented in one Jupyter Notebook and covers:

| Stage | What it does |
|---|---|
| 1. Data cleaning | Removes cancellations, invalid prices, non-product codes and extreme outliers, with a step-by-step cleaning log |
| 2. Business analytics (EDA) | KPIs, monthly revenue trend, top products, top countries, sales by day of week and hour |
| 3. Customer segmentation | RFM analysis + K-Means clustering into 4 customer segments |
| 4. Demand forecasting | Daily demand forecast using lag/rolling features; ML models compared against simple baselines; 30-day forecast |
| 5. Inventory planning | Safety stock and reorder points for the top 10 products |

---

## 📂 Dataset

- **Name:** Online Retail
- **Source:** UCI Machine Learning Repository
- **Link:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Licence:** CC BY 4.0
- **Description:** All transactions from 1 December 2010 to 9 December 2011 for a UK-based online gift-ware retailer (541,909 rows, 8 columns).
- **Columns:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`

The notebook downloads the dataset automatically the first time it runs and saves it as `Online Retail.xlsx`.

**Citation:** Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

---

## 🛠️ Technologies Used

- **Python 3.9+**
- **Jupyter Notebook** (also works in Google Colab)
- **pandas, NumPy** – data cleaning and analysis
- **openpyxl** – reading the Excel dataset
- **Matplotlib, Seaborn** – visualisation
- **scikit-learn** – K-Means, Ridge Regression, Random Forest, Gradient Boosting, evaluation metrics, time-series cross-validation

---

## 📁 Project Files

```
├── KhushbooTiwari_DemandIQ.ipynb      # Complete project code
├── requirements.txt                   # Python dependencies
├── KhushbooTiwari_ProjectReport.docx  # Full project documentation
├── README.md                          # This file
└── outputs/                           # Created when the notebook runs (CSV results)
```

---

## ⚙️ Setup and Run Instructions

**1. Get the project files** and open a terminal in the project folder.

**2. (Optional) Create a virtual environment**

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

**3. Install the dependencies**

```bash
pip install -r requirements.txt
```

**4. Start Jupyter and open the notebook**

```bash
jupyter notebook KhushbooTiwari_DemandIQ.ipynb
```

**5. Run all cells** using **Kernel → Restart & Run All**.

> **Using Google Colab?** Upload `KhushbooTiwari_DemandIQ.ipynb` to Colab and run all cells. The required libraries are already available there.

> **If the automatic download is blocked** (college or office network), download `Online Retail.xlsx` manually from the dataset link above and place it in the same folder as the notebook, then run the notebook again.

---

## 🔍 Key Information

**Data preparation**
- Removes duplicates, cancelled invoices (`InvoiceNo` starting with `C`), rows with non-positive quantity or price, non-product stock codes (postage, fees, vouchers) and extreme quantity outliers (10,000 units or more).
- Rows without a `CustomerID` are kept for sales and demand analysis but excluded from customer segmentation.
- The last day in the file is incomplete and is excluded from forecasting.

**Customer segmentation**
- Recency, Frequency and Monetary value per customer, log-transformed and scaled.
- K-Means with k = 4, chosen using the elbow method and silhouette score.
- Segments: Champions (top value), Loyal Customers, Occasional Buyers, Low Value / At Risk.

**Demand forecasting**
- Target: total units sold per day.
- Features: day of week, day of month, month-end flag, Saturday flag, lags (1, 7, 14, 28 days), rolling mean (7, 28 days) and rolling standard deviation (7 days).
- Baselines: naive (yesterday), seasonal naive (same day last week), 7-day moving average.
- ML models: Ridge Regression, Random Forest, Gradient Boosting.
- Validation: time-based split (last 30 days as test set) plus 3-fold rolling-origin cross-validation.
- Metrics: MAE, RMSE, WAPE and R².
- The best model is re-trained on all data and forecasts the next 30 days recursively.

**Inventory planning**
- Safety stock = Z × σ(weekly demand) × √(lead time in weeks)
- Reorder point = (average weekly demand × lead time) + safety stock
- Assumptions: 2-week lead time and a 95% service level (Z = 1.65), which can be changed in the notebook.

---

## 📤 Outputs

When the notebook runs, these files are saved in the `outputs/` folder:

| File | Content |
|---|---|
| `model_comparison.csv` | Baselines and ML models compared on the test period |
| `forecast_next_30_days.csv` | Forecast of daily demand for the next 30 days |
| `customer_segments_rfm.csv` | RFM values and segment for every customer |
| `inventory_plan_top10.csv` | Safety stock and reorder point for the top 10 products |

---

## ⚠️ Limitations

- The data covers about 12 months, so yearly seasonality (for example the Christmas peak and year-end shutdown) cannot be learned reliably; forecasts are best for short horizons.
- Forecasts are for total daily demand, not for individual products.
- No promotion, price-change or holiday information is available.

## 🚀 Future Improvements

- Add holiday and promotion features and test SARIMA, Prophet, XGBoost or LightGBM.
- Forecast by product category and country.
- Use the Online Retail II dataset (two years of data) to capture full yearly seasonality.
- Build an interactive dashboard with Power BI or Streamlit.

---

## 🙏 Acknowledgements

Thanks to **IBM SkillsBuild**, **BharatCares** and **AICTE** for the internship program, and to the UCI Machine Learning Repository for the dataset.
