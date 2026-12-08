<h1 align="center">🍎 Apple Inc. Stock Market Analysis Dashboard</h1>

<p align="center">
  <b>Power BI Dashboard | 100 Days Performance Analysis | Alpha Vantage API</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/Alpha_Vantage-F2C811?style=for-the-badge" alt="Alpha Vantage API"/>
  <img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="DAX"/>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Excel"/>
</p>

---

## 📄 Project Overview

**Apple Inc. Stock Market Analysis Report** evaluates Apple Inc.'s (AAPL) stock market performance over the latest **100 days** using historical stock market data collected through the **Alpha Vantage API**. Built in Microsoft Power BI, this dashboard supports data-driven financial decision-making.

**Tagline:** Data → Insights → Better Decisions

---

## 🔑 Top KPI Cards

| KPI | Value |
|-----|-------|
| Latest Open Price | 31.79K *(aggregated)* |
| Latest Close Price | 31.83K *(aggregated)* |
| Average Close | 318.31 |
| Average Open | 317.90 |
| Total Volume | 5bn *(Exact: 4,998,979,687)* |
| Lowest Open | 275.00 |
| Highest Open | 346.95 |
| Lowest Close | 275.15 |
| Highest Close | 343.46 |

**Active Filters:**
- **Date Range:** 29-05-2026 to 20-10-2026
- **Weekday Slicer:** Friday, Monday, Thursday, Tuesday, Wednesday

---

## 📊 Dashboard Pages

### Page 1 — Cover & Project Overview
- Title: Apple Inc. Stock Market Analysis Report
- Purpose: Analyze Apple's historical stock performance, identify price fluctuations and trading patterns, compare monthly performance, understand changes in trading activity.
- Data Source: Alpha Vantage API
- Tools: Microsoft Power BI, DAX, Interactive Elements

**Key Features:**
1. KPI Cards (opening, closing, highest, lowest price, total volume, averages)
2. Price Trend Analysis (closing price trend, opening vs. closing, high & low range)
3. Trading Volume Insights (daily and monthly volume, distribution, trends)
4. Monthly Summary Table (average prices and total volume by month)
5. Interactive Filters (date range and weekday filters)

---

### Page 2 — Interactive Power BI Dashboard ("Reports" View)

#### 1. Closing Price Trends (100 Days) — Line Chart
- X-axis: Jun 2026 to Oct 2026 | Y-axis: Price (USD) ~275 to 350
- Trend: Starts above 300 (late May/June), dips below 300 (~275) in late June/early July, then recovers and trends upward through August–October toward ~343.

#### 2. Opening vs Closing Price — Dual Line Chart
- Series: Sum of open (red) and Sum of close (white)
- Both lines track closely, dipping late June/early July, climbing steadily Sept–Oct 2026.

#### 3. High and Low Price Range — Dual Line Chart
- Series: Sum of high (green) and Sum of low (red)
- Daily high-low band moves in tandem—dipping late June/early July, rising toward October 2026.

#### 4. Sum of Volume by Month — Pie Chart
| Month | Volume | Share |
|-------|--------|-------|
| June | 1bn | 28.03% |
| July | 1bn | 23.98% |
| August | 1bn | 18.05% |
| September | 1bn | 17.99% |
| October | 1bn | 10.54% |
| May | 0bn | 1.40% |

#### 5. Trading Volume Over Time — Column Chart
- X-axis: Day of month (0–31) | Y-axis: Volume (0.0bn to 0.3bn)
- Bars mostly range 0.12bn–0.22bn; spike near day 26 (~0.28bn); lower volume around days 29–31.

#### 6. Monthly Summary Table
| Month | Avg Close | Avg Open | Avg High | Avg Low | Total Volume |
|:------|:----------|:---------|:---------|:--------|:-------------|
| May | 312.06 | 311.78 | 315.00 | 309.53 | 70,026,752 |
| June | 296.42 | 297.89 | 301.75 | 293.38 | 1,401,452,677 |
| July | 322.29 | 319.82 | 324.75 | 317.04 | 1,198,909,236 |
| August | 310.19 | 310.02 | 313.09 | 306.88 | 902,409,129 |
| September | 331.06 | 330.54 | 334.51 | 327.33 | 899,301,954 |
| October | 338.38 | 338.21 | 341.36 | 335.64 | 526,879,939 |
| **Total** | **318.31** | **317.90** | **321.75** | **314.63** | **4,998,979,687** |

---

### Page 3 — Conclusion & Visual Analysis

**Key Insights:**
- Apple's stock price fluctuated during the 100-day period before trending upward toward October 2026.
- **Closing Price Trends:** Sum of close increased by **10.49%** between May 27, 2026 and October 16, 2026; started trending up July 6, 2026 (+9.85% / +30.80 in 3.33 months).
- **Opening vs. Closing:** Sum of open (+12.24%) and Sum of close (+10.49%) both trended up between May 27 and October 16, 2026.
- **High and Low Price Range:** Sum of high (+11.03%) and Sum of low (+10.43%) both trended up between May 27 and October 16, 2026.
- **Volume by Month:** June accounted for **27.88%** of total volume.
- **Trading Volume Over Time:** Trended down (-7.83% between Jan 1 and Jan 31), started trending up Jan 23 (+39.53%).

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI** — Dashboard development and visualization
- **Alpha Vantage API** — Stock market data source
- **DAX** — Measures and KPI calculations
- **Interactive Elements** — Charts, KPI cards, slicers, tables

---

## 📁 Repository Structure

apple-stock-dashboard/
├── README.md
├── data/
│   └── Apple_Stock_Data.csv        ← Optional source data
├── reports/
│   └── Apple_Stock_Dashboard.pdf   ← Upload your PDF here
└── screenshots/
    ├── page1-overview.png
    └── page2-stock-analysis.png

---

## 🚀 How to View

1. Download `Apple_Stock_Dashboard.pdf` from the `reports/` folder
2. Open in any PDF viewer (Chrome, Adobe Acrobat, Edge, etc.)
3. Review all pages: Overview, Interactive Dashboard, and Conclusion

> ⚠️ The interactive Power BI file (.pbix) cannot be shared directly. This PDF is a static export of the dashboard for review purposes.

---

<p align="center">
  ⭐ Star this repo if you find it helpful!
</p><img width="3075" height="1763" alt="appl_stock_data_page-0003" src="https://github.com/user-attachments/assets/62054450-e02f-4fad-ab22-1619037eb5b0" />
<img width="3075" height="1763" alt="appl_stock_data_page-0001" src="https://github.com/user-attachments/assets/10bb7dcf-362f-4e3a-8f80-e14d70b03301" />
<img width="3075" height="1763" alt="appl_stock_data_page-0002" src="https://github.com/user-attachments/assets/1b391592-ae7e-40a9-a9cd-9fb2f82ef877" />
