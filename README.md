# Customer Shopping Trends Data Analysis (Python, SQL & Power BI)

An end-to-end data analytics portfolio project analyzing retail customer shopping behavior across 3,900 transactions. The workflow covers data cleaning and feature engineering in Python, business intelligence querying in SQL, interactive dashboarding in Power BI, and stakeholder reporting.

## Business Problem

A retail company wants to better understand its customers' shopping behavior to improve sales, customer satisfaction, and long-term loyalty. Specifically, the analysis answers:

> *"How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?"*

## Tech Stack

- **Python (`pandas`, `sqlalchemy`)**: Data ingestion, exploratory data analysis (EDA), missing-value imputation, feature engineering, and database loading.
- **SQL (PostgreSQL / MySQL / MS SQL Server)**: Business question queries covering revenue, customer segmentation, discounts, shipping preferences, and product rankings.
- **Power BI**: Interactive dashboard (`customer_behavior_dashboard.pbix`) for visual exploration of KPIs and trends.
- **Reporting**: Business problem statement, analytical report (`.pdf`), and stakeholder presentation (`.pptx`).

## Dataset Summary

- **File**: `customer_shopping_behavior.csv`
- **Size**: 3,900 rows × 18 columns
- **Key Features**:
  - **Customer Demographics**: `Customer ID`, `Age`, `Gender`, `Location`, `Subscription Status`
  - **Purchase Details**: `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Season`, `Size`, `Color`
  - **Shopping Behavior**: `Discount Applied`, `Promo Code Used`, `Previous Purchases`, `Frequency of Purchases`, `Review Rating`, `Shipping Type`, `Payment Method`

## Repository Structure

```text
customer-shopping-trends-analysis/
├── customer_shopping_behavior.csv              # Raw transactional dataset (3,900 records)
├── Customer_Shopping_Behavior_Analysis.ipynb   # Python EDA, cleaning, feature engineering & DB load
├── customer_behavior_sql_queries.sql           # 10 SQL business analysis queries
├── customer_behavior_dashboard.pbix            # Power BI interactive dashboard
├── Business Problem  Document.pdf              # Business problem statement & deliverables
├── Customer Shopping Behavior Analysis.pdf     # Full analytical report
├── Customer-Shopping-Behavior-Analysis.pptx    # Stakeholder presentation deck
├── requirements.txt                            # Python dependencies
├── LICENSE                                     # MIT License
└── README.md                                   # Project documentation
```

## How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/sharmasumit16/customer-shopping-trends-analysis.git
   cd customer-shopping-trends-analysis
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Data Preparation & EDA (`Customer_Shopping_Behavior_Analysis.ipynb`)**
   - Imputes missing `Review Rating` values using the median rating per `Category`.
   - Standardizes column names to `snake_case`.
   - Engineers `age_group` (`Young Adult`, `Adult`, `Middle-aged`, `Senior`) and `purchase_frequency_days`.
   - Drops redundant `promo_code_used` column after verifying equivalence with `discount_applied`.
   - Loads the cleaned `customer` table into PostgreSQL, MySQL, or MS SQL Server (configure credentials via environment variables or placeholders in the notebook).

4. **Run SQL Business Queries (`customer_behavior_sql_queries.sql`)**
   Execute the 10 queries against your `customer` table to answer:
   - Total revenue by gender
   - High-spending discount users (above-average spend)
   - Top 5 products by average review rating
   - Standard vs. Express shipping average purchase amount
   - Subscribers vs. non-subscribers spend and revenue comparison
   - Top 5 products with the highest discount rate
   - Customer segmentation (`New`, `Returning`, `Loyal`)
   - Top 3 most purchased products per category
   - Repeat buyers (>5 previous purchases) subscription likelihood
   - Revenue contribution by age group

5. **Explore the Power BI Dashboard (`customer_behavior_dashboard.pbix`)**
   - Open in Power BI Desktop and connect to your SQL database to refresh and interact with the visuals.

## Key Business Recommendations

- **Boost Subscriptions**: Promote exclusive subscriber perks to convert repeat buyers (only ~27% of customers are currently subscribed).
- **Customer Loyalty Programs**: Reward returning buyers to transition them into the `Loyal` segment.
- **Review Discount Policy**: Monitor high-discount-rate items (e.g., Hat, Sneakers, Coat) to balance volume with profit margins.
- **Product Positioning**: Feature top-rated and best-selling items across categories in marketing campaigns.
- **Targeted Marketing**: Focus campaigns on high-revenue age groups (`Young Adult` and `Middle-aged`) and Express shipping users.

## Author

**Sumit Sharma** — [GitHub](https://github.com/sharmasumit16)

## License

This project is licensed under the [MIT License](LICENSE).
