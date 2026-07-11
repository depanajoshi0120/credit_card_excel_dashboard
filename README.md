# Credit Card Transaction Analysis Dashboard

## Objective
To analyze credit card spending patterns across Indian cities, 
expense categories, and card types (2013–2015) to identify 
customer behavior trends and high-value segments.

## Dashboard Preview
![Dashboard](credit_card_dashboard.png)

## Tools Used
- Microsoft Excel (Pivot Tables, Charts, Slicers, Dashboard)
- Dataset: Credit Card Spending Habits in India (Kaggle)

## Data Validation
- 26,052 transactions analyzed
- No duplicate records found
- No null or missing values detected
- City names standardized (removed ", India" suffix)

## Calculated Columns Added
- Spend_Category: Classified transactions as Low/Medium/High
- Quarter: Extracted Q1-Q4 from transaction date
- Day_Type: Classified transactions as Weekday/Weekend

## Key Insights
- Total spend of ₹4,074 Cr recorded across 3 years
- Greater Mumbai is the highest spending city
- Bills is the top expense category (₹90 Cr)
- 71% of spending happens on Weekdays suggesting 
  utility and bill payments drive card usage
- Q1 and Q4 show highest spending — festival and 
  new year season drives peak transactions
- High value transactions (>₹2L) are only 34% of 
  volume but drive 58% of total spend
- All four card types show similar spend distribution 
  suggesting diverse customer segments

## Dashboard Features
- 4 KPI cards: Total Spend, Avg Transaction, 
  Total Transactions, Top City
- 7 interactive charts
- Interactive slicers: Year, Card Type, Gender
- Charts: City spend, Category breakdown, 
  Monthly trend, Card type distribution,
  Quarterly trend, Weekday vs Weekend,
  Spend category analysis

## Dataset
- 26,052 transactions
- Period: 2013–2015
- Columns: City, Date, Card Type, 
  Expense Type, Gender, Amount
## Dashboard Preview
![Dashboard](card_dashboard.png)

