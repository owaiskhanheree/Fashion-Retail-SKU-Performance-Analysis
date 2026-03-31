# Fashion & Retail SKU Performance Analysis

Interactive Tableau dashboard analyzing supermarket retail data at the SKU level across product lines, branches, and time periods to support merchandising, pricing, and inventory decisions.

[![Tableau Dashboard](https://img.shields.io/badge/Tableau-Public_Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/muhammad.owais.khan1934/viz/Fashion-RetailSKUPerformanceAnalysis/Dashboard2)

## Business Context

Retail merchandising teams need data-driven visibility into product-level performance to make informed decisions about assortment planning, pricing strategy, and inventory allocation. This project analyzes ~1,000 transaction records across six product lines and three store branches to uncover patterns in revenue generation, customer behavior, and operational efficiency.

## Dataset

| Attribute | Detail |
|-----------|--------|
| **Source** | Supermarket sales transaction records |
| **Records** | 1,000 transactions |
| **Time Period** | January -- March 2019 |
| **Branches** | 3 (Yangon, Naypyitaw, Mandalay) |
| **Product Lines** | Fashion accessories, Health and beauty, Electronic accessories, Food and beverages, Sports and travel, Home and lifestyle |
| **Features** | Invoice ID, Branch, City, Customer type, Gender, Product line, Unit price, Quantity, Tax, Total, Date, Time, Payment method, COGS, Gross margin %, Gross income, Rating |

## Key Questions

- Which product lines generate the highest revenue and gross income across branches?
- How do customer segments (Member vs. Normal) differ in purchasing behavior?
- What are the peak hours and days for transaction volume?
- How does branch-level performance vary in terms of revenue and customer ratings?
- Which payment methods are most prevalent across product categories?

## Dashboard Components

| View | Purpose |
|------|---------|
| **Branch Revenue & Rating** | Compares total revenue and average customer rating across the three branches |
| **Peak Hour Analysis** | Identifies high-traffic time windows to inform staffing and promotion scheduling |
| **Product Line Breakdown** | Revenue and quantity distribution across six product categories |
| **Customer Segmentation** | Member vs. Normal customer spending patterns and category preferences |
| **Payment Analysis** | Distribution of payment methods (Ewallet, Cash, Credit card) by branch and product line |

## Methods

1. **Data Preparation** -- Cleaned and validated transaction-level data; standardized date/time fields and created derived columns for margin analysis
2. **Exploratory Analysis** -- Profiled revenue distribution by product line, branch, and time period to identify high-level patterns
3. **Dashboard Design** -- Built interactive Tableau dashboard with filters for branch, product line, customer type, and date range
4. **Insight Synthesis** -- Translated analytical findings into actionable recommendations for merchandising and operations teams

## Tools & Technologies

| Tool | Use |
|------|-----|
| **Tableau 2024.3** | Dashboard design, calculated fields, interactive visualizations |
| **Excel / CSV** | Data cleaning, validation, and preparation |
| **PowerPoint** | Stakeholder presentation of methodology and findings |

## Repository Structure

```
.
├── README.md
├── Fashion_Retail_SKU_Dashboard.twbx      # Tableau packaged workbook (interactive dashboard)
├── Fashion_Product_Performance-Group7.pptx # Group presentation with methodology and findings
└── data/
    └── supermarket_sales.csv              # Source dataset (1,000 transaction records)
```

## Getting Started

1. **View online** -- Open the [Tableau Public dashboard](https://public.tableau.com/app/profile/muhammad.owais.khan1934/viz/Fashion-RetailSKUPerformanceAnalysis/Dashboard2) in your browser
2. **Open locally** -- Download `Fashion_Retail_SKU_Dashboard.twbx` and open in Tableau Desktop 2024.3+
3. **Explore the data** -- The raw dataset is available in `data/supermarket_sales.csv` for independent analysis

## Author

**Muhammad Owais Khan**
[GitHub](https://github.com/owaiskhanheree) | [LinkedIn](https://www.linkedin.com/in/owaiskhann/)

Completed as part of graduate coursework at Clark University.

## License

MIT License
