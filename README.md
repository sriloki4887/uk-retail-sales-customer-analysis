# uk-retail-sales-customer-analysis
UK Retail Sales and Customer Insights Analysis using Python, SQL and Plotly.
# UK Retail Sales & Customer Insights Analysis

## Project Overview
This project analyses the purchasing and sales performance of a UK-based online retailer using the UCI Online Retail II dataset.

The objective is to identify sales trends, top-performing products, valuable customers and country-level revenue patterns using Python, SQL and interactive visualisations.

## Business Objectives
- Analyse overall retail sales performance.
- Identify the highest-revenue products.
- Understand customer purchasing behaviour.
- Compare revenue across countries.
- Examine monthly sales trends.
- Generate actionable business insights.

## Dataset
- **Source:** [UCI Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online_retail%2Bii)
- **Original records:** 1,067,371
- **Original columns:** 8
- **Period:** December 2009 – December 2011
- **Data:** Invoices, products, quantities, prices, dates, customers and countries.

After cleaning and filtering, the sales analysis contained 1,041,670 records.

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- SQLite and SQL
- Google Colab
- GitHub

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | £20,972,594.57 |
| Total Orders | 40,077 |
| Total Customers | 5,878 |
| Products Sold | 11,420,305 |
| Average Order Value | £523.31 |

## Key Findings

### 1. Product Performance
- Regency Cakestand 3 Tier generated the highest product revenue (£344,563.25).
- Manual and DOTCOM POSTAGE were also among the highest-revenue entries.
- Product revenue and product quantity rankings were analysed separately.

### 2. Customer Insights
- 5,878 customers were identified with customer IDs.
- Customer spending and order frequency were analysed.
- 4,255 customers made repeat purchases.

### 3. Country Performance
- The United Kingdom generated approximately £17.87 million in revenue.
- EIRE and the Netherlands were the next highest-revenue countries.

### 4. Sales Trends
- Monthly revenue and order trends were examined.
- A year-versus-month revenue heatmap was created.
- Monthly patterns were compared across the available years.

## Data Visualisations

The project includes:
- Monthly revenue trend
- Top 10 products by revenue
- Top 10 products by quantity
- Top 5 products revenue donut chart
- Top 10 customers by spending
- Top 10 frequent customers
- Customer spending distribution
- Top 10 countries by revenue
- Top countries by customer count
- Top 5 countries revenue share
- Monthly revenue heatmap
- Average monthly sales chart

## SQL Analysis
SQL queries using SQLite were used to analyse:
- Overall sales performance
- Top-performing products
- Country-level revenue
- Repeat customers
- Average order value

## Business Recommendations
- Focus on high-revenue products to support inventory planning.
- Develop customer retention strategies for repeat purchasers.
- Investigate purchasing patterns across international markets.
- Use monthly sales trends to support seasonal planning.
- Monitor high-value customers and their purchasing frequency.

## Project Structure
```text
uk-retail-sales-customer-analysis/
│
├── notebooks/
├── visualisations/
├── dashboard/
├── README.md
└── .gitignore
```

## Project Deliverables
- Data analysis notebook
- SQL analysis
- Visualisation images
- Interactive Plotly dashboard
- Business insights and recommendations

## Author
MSc Data Science Graduate

**GitHub:** [sriloki4887](https://github.com/sriloki4887)
