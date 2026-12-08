# Data Analyst – Practical Project

# Food Delivery Operations and Profitability Analysis

Beginner to Intermediate | Hands-on Project | Data Cleaning | Business Analysis | Portfolio-ready

**Company:** QuickBite (fictional food delivery platform)
**Industry:** Food Tech / Quick Commerce / E-commerce
**Department:** Operations and Business Intelligence
**Your Role:** Junior Data Analyst
**Project:** Order Data Preparation, Delivery Performance and Profitability Analysis
**Reporting period:** 1 January 2026 to 31 March 2026

## Why this project

Food delivery, e-commerce and quick commerce are among the biggest hiring areas for analysts in India (Swiggy, Zomato, Zepto, Blinkit, Amazon, Flipkart and many startups). Their analysts work on exactly these problems: messy order data, thin margins, discount spend, delivery delays and cancellations. If you complete this project properly, you can show a recruiter that you understand real business data, not just tools.

## 1. Business understanding

### Company background

QuickBite is a food delivery platform that connects customers, restaurants and delivery partners across several Indian cities. The company earns money in three ways:

- **Commission** from restaurants: 20% of the item total of every delivered order.
- **Delivery fee** paid by the customer (sometimes waived as a promotion).
- **No revenue from cancelled orders**, but a rider may already have been dispatched, so cost can still occur.

The company also **funds customer discounts itself**, and pays a **delivery cost** to the rider for every dispatched order.

The company serves five restaurant cuisines in the sample: North Indian, South Indian, Chinese, Italian and Fast Food.

### The problem

Management has noticed:

- Order volume is growing, but profit is not growing at the same rate.
- Some orders appear twice in the system.
- Some customer names, ratings and delivery times are missing.
- City names are written in different ways, so city reports do not match.
- Some order amounts do not match the discount and delivery fee rules.
- Cancellation numbers are unclear.
- Nobody can say clearly which restaurants, cities or discount levels are making money.

You have been hired to investigate and explain what is happening.

### Your business objective

Prepare the raw order data, then give management reliable, evidence-based insights. Management wants answers to these questions:

1. What is the platform's total gross order value (GOV) and total platform revenue?
2. Which cuisine generates the highest order value?
3. Which city performs best?
4. Which restaurants generate the highest contribution margin?
5. Which month has the highest orders and sales?
6. Which payment method is most commonly used?
7. What percentage of orders are cancelled, and what does cancellation cost?
8. Are discounts hurting profitability?
9. Which customers contribute the most revenue?
10. Are late deliveries linked to poor ratings?
11. What improvements can increase profit?

## 2. Understand the dataset

You have received a raw order dataset with these columns.

| Column | Business meaning |
| --- | --- |
| Order_ID | Unique order identification |
| Order_Date | Date the order was placed |
| Customer_ID | Unique customer identification |
| Customer_Name | Name of customer |
| City | Customer city |
| Restaurant | Restaurant that prepared the order |
| Cuisine | Cuisine category of the restaurant |
| Item_Total | Food value before discount (INR) |
| Discount | Discount given by the platform (percentage of Item_Total) |
| Delivery_Fee | Fee charged to the customer (INR) |
| Final_Amount | Amount the customer pays (INR) |
| Delivery_Cost | Amount paid to the delivery partner (INR) |
| Delivery_Time_Min | Minutes from order to delivery |
| Rating | Customer rating from 1 to 5 |
| Order_Status | Delivered, Pending or Cancelled |
| Payment_Mode | Payment method |

### Business rules (accounting rules of the company)

- Final_Amount = Item_Total x (1 - Discount) + Delivery_Fee
- Commission revenue = 20% of Item_Total (only for Delivered orders)
- Platform revenue = Commission revenue + Delivery_Fee - Discount_Amount (only for Delivered orders)
- Contribution margin = Platform revenue - Delivery_Cost
- Target delivery time: 45 minutes or less. Above 90 minutes is treated as a suspected data error or an extreme delay and must be investigated.
- Valid reporting period: 1 Jan 2026 to 31 Mar 2026.

## 3. Raw order dataset

**Intentionally contains data quality issues.** The sample has 25 records, including missing values, duplicates, inconsistent formats, incorrect values and business-rule problems. Clean the data rather than simply delete every suspicious record.

Copy the data below into a file named `quickbite_orders_raw.csv`.

```csv
Order_ID,Order_Date,Customer_ID,Customer_Name,City,Restaurant,Cuisine,Item_Total,Discount,Delivery_Fee,Final_Amount,Delivery_Cost,Delivery_Time_Min,Rating,Order_Status,Payment_Mode
5001,2026-01-03,C101,Rohan Mehta,Delhi,Spice Route,North Indian,450,10%,40,445,35,32,4,Delivered,UPI
5002,03/01/2026,C102,Ananya Singh,Gurgaon,Pizza Point,Italian,600,0,50,650,40,41,3,Delivered,Credit Card
5003,2026-01-05,C103,Vikram Rao,Bengaluru,Dosa Darbar,South Indian,320,20%,30,286,30,28,5,Delivered,upi
5004,2026-01-07,C104,,Mumbai,Burger Hub,Fast Food,380,0.15,45,368,38,36,4,Delivered,Cash
5005,2026-01-09,C105,Sneha Kapoor,delhi,Wok Express,Chinese,520,10%,0,468,35,45,2,Delivered,UPI
5006,2026-01-12,C101,Rohan Mehta,Delhi,Biryani Bazaar,North Indian,700,25%,40,565,38,52,2,Delivered,UPI
5007,2026-01-14,C106,Arjun Nair,Kochi,Dosa Darbar,South Indian,280,0,35,315,30,30,,Delivered,Debit Card
5008,2026-01-15,C107,Pooja Verma,Noida,Pizza Point,Italian,850,30%,0,595,45,58,1,Delivered,Wallet
5009,2026-01-18,C108,Karan Malhotra,Delhi,Burger Hub,Fast Food,300,10%,40,310,35,,,Cancelled,UPI
5010,2026-01-20,C109,Meera Iyer,Bangalore,Spice Route,North Indian,480,10%,40,472,35,35,4,Delivered,Credit Card
5011,2026-01-22,C110,Rahul Khanna,Gurgaon,Wok Express,Chinese,-450,0,40,-410,35,38,3,Delivered,UPI
5012,2026-01-25,C111,Divya Sharma,Mumbai,Pizza Point,Italian,640,15%,50,594,40,44,4,Delivered,UPI
5013,2026-01-27,C112,Aditya Joshi,Delhi,Biryani Bazaar,North Indian,560,0,40,600,36,150,2,Delivered,Cash
5014,2026-01-30,C103,Vikram Rao,Bengaluru,Dosa Darbar,South Indian,350,10%,30,345,30,29,5,Delivered,UPI
5015,2026-02-02,C113,Nisha Gupta,Delhi,Wok Express,Chinese,420,10%,40,400,35,37,4,Delivered,Credit card
5016,2026-02-04,C114,Imran Sheikh,Hyderabad,Biryani Bazaar,North Indian,750,20%,0,600,42,48,5,Delivered,UPI
5017,2026-02-06,C102,Ananya Singh,Gurgaon,Burger Hub,Fast Food,330,0,45,375,38,33,4,Delivered,Credit Card
5018,2026-02-09,C115,Tanvi Desai,Mumbai,Pizza Point,Italian,900,40%,0,540,48,62,2,Delivered,Wallet
5019,2026-02-11,C116,Sahil Bansal,Delhi,Spice Route,North Indian,500,0,40,540,0,,,Cancelled,Cash
5001,2026-01-03,C101,Rohan Mehta,Delhi,Spice Route,North Indian,450,10%,40,445,35,32,4,Delivered,UPI
5020,2026-02-14,C117,Priya Menon,Kochi,Dosa Darbar,South Indian,300,10%,30,300,28,31,5,Delivered,UPI
5021,2027-04-01,C118,Gaurav Saxena,Noida,Wok Express,Chinese,460,10%,40,454,35,40,4,Delivered,UPI
5022,2026-02-20,C119,Rhea Kulkarni,Pune,Pizza Point,Italian,720,20%,50,626,45,46,3,Pending,Debit Card
5014,2026-01-30,C103,Vikram Rao,Bengaluru,Dosa Darbar,South Indian,350,10%,30,345,30,31,4,Delivered,UPI
5024,2026-03-05,C112,Aditya Joshi,New Delhi,Spice Route,North Indian,510,10%,40,499,36,33,3,Delivered,PhonePe
```

**Stretch option (recommended for your portfolio):** 25 rows is only a practice sample. Write a Python script with `pandas`, `numpy` and `random` to generate 5,000 to 10,000 similar orders across 3 months, with the same kinds of planted errors. Working with larger data is what makes the project look real.

## 4. Identify the data quality issues

Before cleaning, investigate these issues yourself. Write down every issue you find first.

| Issue | Example | What you should do |
| --- | --- | --- |
| Missing values | Customer name blank for C104; Rating blank | Investigate and handle differently for each column |
| Exact duplicate | Order 5001 appears twice | Verify all columns match, then remove the extra row |
| Conflicting duplicate | Order 5014 appears twice with different delivery time and rating | Do not delete blindly; decide which version to keep and document why |
| Inconsistent dates | 03/01/2026 vs 2026-01-03 | Decide day-first or month-first and justify it |
| Inconsistent city | Delhi, delhi, New Delhi; Bengaluru, Bangalore | Standardize categories |
| Inconsistent payment mode | UPI, upi, PhonePe; Credit Card, Credit card | Standardize categories |
| Discount formats | 10%, 0.15, 0 | Convert to one numeric format |
| Negative amount | Order 5011 has Item_Total of -450 | Investigate: refund, return or data entry error? |
| Incorrect Final_Amount | Order 5015 does not follow the pricing rule | Recalculate and compare |
| Delivery time outlier | Order 5013 shows 150 minutes | Investigate: real delay or system error? |
| Future date | Order 5021 dated 2027-04-01 | Verify against the reporting period |
| Cancelled orders | Orders 5009 and 5019 | Define how they affect revenue and cost |
| Pending order with rating | Order 5022 is Pending but has rating 3 | Investigate status logic |
| Free delivery | Delivery_Fee is 0 on several orders | Valid promotion or error? Check against rules |

**Important:** Some suspicious records may be valid business transactions. Document your assumptions before changing anything.

## 5. Your practical data preparation tasks

Complete these tasks as if you are working for QuickBite.

### Task 1: Data inspection

- Find the total number of rows and columns.
- Check the data type of each column.
- Understand the meaning of each column.
- Identify the unique identifiers (which column should be unique, and which should not).

### Task 2: Missing value handling

- Count missing values in each column.
- Decide how to treat missing customer names (hint: can you recover it from other rows of the same Customer_ID?).
- Decide how to treat missing ratings and missing delivery times for cancelled orders. Should you fill them, leave them blank or exclude them from averages?
- Document every treatment and the reason.

### Task 3: Duplicate identification

- Identify duplicate Order_IDs and count them.
- Check whether each duplicate is exact or conflicting.
- Remove accidental duplicates and keep a log of removed rows.

### Task 4: Data standardization

- Standardize date formats.
- Standardize city names.
- Standardize payment methods (map PhonePe to UPI and explain why).
- Convert discounts into a decimal format (0.10, 0.15, ...).
- Trim spaces and fix text casing in all text columns.

### Task 5: Data validation

Check these business rules:

- Item_Total and Delivery_Fee should not be negative.
- Discount should be between 0 and 1 (0% to 100%).
- Final_Amount should equal Item_Total x (1 - Discount) + Delivery_Fee.
- Delivered orders must have a delivery time and should not exceed a sensible upper limit.
- Ratings must be between 1 and 5 and should exist only for delivered orders.
- Cancelled and Pending orders must not be counted as completed revenue.
- Order dates must fall within the reporting period.

Create a validation flag column (for example `Validation_Flag`) listing which rule each row breaks. Do not just delete rows.

### Task 6: Data transformation

Create these additional columns:

| New column | Calculation |
| --- | --- |
| Discount_Amount | Item_Total x Discount |
| Expected_Final_Amount | Item_Total - Discount_Amount + Delivery_Fee |
| Commission_Revenue | 20% x Item_Total (Delivered orders only, otherwise 0) |
| Platform_Revenue | Commission_Revenue + Delivery_Fee - Discount_Amount (Delivered only) |
| Contribution_Margin | Platform_Revenue - Delivery_Cost |
| Order_Month | Month extracted from Order_Date |
| Order_Week | Week number extracted from Order_Date |
| Delivery_Bucket | On time (up to 45 min), Delayed (46 to 90 min), Extreme (above 90 min) |
| Discount_Band | None, Low (1 to 10%), Medium (11 to 20%), High (above 20%) |
| Is_Cancelled | 1 if cancelled, otherwise 0 |

## 6. Business analysis tasks

Once your dataset is clean, answer these business questions.

| No. | Business question | Analysis required |
| --- | --- | --- |
| 1 | What is total GOV and platform revenue? | SUM of Final_Amount and Platform_Revenue for delivered orders |
| 2 | Which cuisine sells the most? | Cuisine-wise order value |
| 3 | Which city performs best? | City-wise orders, revenue and margin |
| 4 | Which restaurant gives the best contribution margin? | Restaurant-wise margin |
| 5 | Which month is the strongest? | Monthly trend of orders and sales |
| 6 | Which payment method is most popular? | Payment method count and share |
| 7 | What is the cancellation rate and its cost? | Cancelled orders divided by total orders, plus delivery cost wasted |
| 8 | Who are the top customers? | Customer ranking by revenue and order count |
| 9 | Do discounts reduce profitability? | Contribution margin by discount band |
| 10 | Do late deliveries get lower ratings? | Average rating by delivery bucket |
| 11 | Which restaurants or cities need action? | Compare sales, margin, delivery time and rating |

## 7. Suggested dashboard design

Build a QuickBite Performance Dashboard in Power BI (or Tableau or Looker Studio).

**KPI cards**

- Total Orders
- Gross Order Value (GOV)
- Platform Revenue
- Contribution Margin and Margin %
- Average Order Value (AOV)
- Cancellation Rate
- Average Delivery Time
- On-time Delivery %

**Charts**

- Weekly or monthly orders and GOV trend: line chart
- Cuisine-wise GOV: bar chart
- City-wise orders and margin: bar chart or map
- Top 5 and bottom 5 restaurants by margin: bar chart
- Payment method share: donut chart
- Contribution margin by discount band: column chart
- Delivery time bucket vs average rating: column chart

**Filters (slicers)**

- Order Date
- City
- Cuisine
- Restaurant
- Order Status
- Discount Band

## 8. Tools to use for this project

| Tool | Practical assignment |
| --- | --- |
| Excel | Inspect the raw data, mark errors, remove duplicates, build a pivot summary |
| SQL | Find duplicates and NULLs, write CASE WHEN rules, aggregate, rank with window functions |
| Python (pandas) | Clean, validate, transform and run exploratory analysis; optionally generate bigger data |
| Power BI | Build the interactive dashboard with DAX measures |

### Starter hints

**SQL ideas**

- Duplicates: `SELECT Order_ID, COUNT(*) FROM orders GROUP BY Order_ID HAVING COUNT(*) > 1;`
- Contribution margin by discount band using `CASE WHEN` and `GROUP BY`.
- Top customer per city using `ROW_NUMBER() OVER (PARTITION BY City ORDER BY revenue DESC)`.
- Month-on-month growth using `LAG()`.

**Python ideas**

- `df.isna().sum()`, `df.duplicated(subset=['Order_ID'])`, `pd.to_datetime(..., errors='coerce')`
- `df['City'].str.strip().str.title().replace({'New Delhi': 'Delhi', 'Bangalore': 'Bengaluru'})`
- `np.where` for validation flags, `groupby` and `pivot_table` for analysis.

## 9. Project deliverables

At the end you should have:

1. Raw order dataset (untouched copy).
2. Data quality assessment (issue log with counts).
3. Data cleaning documentation with every assumption.
4. Cleaned order dataset.
5. SQL queries and a Python cleaning script.
6. Business analysis report (2 to 4 pages).
7. Power BI dashboard (.pbix) with screenshots.
8. Final business recommendations (one page, written for a manager).

## 10. How to approach this project professionally

| Phase | Your responsibility |
| --- | --- |
| Phase 1 | Understand the business and how QuickBite makes money |
| Phase 2 | Understand the dataset and the accounting rules |
| Phase 3 | Inspect data quality and log issues |
| Phase 4 | Clean and transform data |
| Phase 5 | Validate business rules |
| Phase 6 | Perform business analysis |
| Phase 7 | Build the dashboard |
| Phase 8 | Present insights and recommendations to management |

## Final assignment: Think like a Data Analyst

Imagine your manager asks:

**"Orders are growing every month, but our profit per order is falling. Can you find out why?"**

Use the dataset to investigate:

- Are discounts too high, and do high discounts create loss-making orders?
- Are free-delivery promotions eating the margin?
- Do some cuisines or restaurants earn very little after delivery cost?
- Are some cities underperforming on delivery time or rating?
- How much money and rider cost is lost on cancelled orders?
- Do slow deliveries lead to poor ratings and therefore customer loss?

Your job is not just to produce numbers. Your job is to explain what is happening in the business and recommend what management should do.

**Project success criteria:** Your data is clean, your calculations are validated, your assumptions are documented, and your recommendations are supported by evidence.

## 11. Recommended learning sequence

Complete the project in four stages rather than all at once.

1. **Stage 1: Excel data preparation.** Clean the raw dataset, find duplicates, missing values and invalid values, and standardize formats. Start here.
2. **Stage 2: SQL data analysis.** Use `SELECT`, `WHERE`, `GROUP BY`, `CASE WHEN`, `JOIN`, aggregates and window functions.
3. **Stage 3: Python data cleaning and EDA.** Use pandas for missing values, duplicates, data types, outliers and validation.
4. **Stage 4: Power BI dashboard.** Build KPIs, charts, filters and a short insight summary.

**My recommendation:** Do not clean the data immediately. First inspect it and write down every issue you find. That is exactly how a real analyst approaches a new business dataset.

## 12. How to showcase this project (important for freshers)

A finished project only helps you if recruiters can see it.

**GitHub repository structure**

- `data/raw/` and `data/clean/`
- `sql/` (cleaning and analysis queries)
- `notebooks/` (Python cleaning and EDA)
- `dashboard/` (.pbix file and screenshots)
- `reports/` (assumptions log, insights report, recommendations)
- `README.md` with the business problem, your approach, key findings and screenshots

**What to put in the README**

- The business problem in two sentences.
- Your top 3 to 5 findings with numbers (for example: "Orders with discounts above 20% had negative contribution margin").
- Your recommendations.
- Tools used and how to run the project.

**Sample resume bullets (replace with your real numbers)**

- Cleaned and validated a food delivery order dataset (duplicates, missing values, invalid amounts, inconsistent categories) using Python and SQL, documenting 14 data quality issues and business-rule assumptions.
- Analysed contribution margin by discount band and found that high-discount orders turned loss-making, recommending a discount cap that could improve margin.
- Built an interactive Power BI dashboard with 8 KPIs and 7 visuals for orders, margin, cancellations and delivery performance.

**Interview questions this project prepares you for**

- How did you decide whether a duplicate was accidental or valid?
- How did you handle outliers like a 150-minute delivery?
- Why did you treat cancelled orders the way you did?
- How do you measure whether a discount is worth it?
- What would you do differently with a million rows?

## 13. Answer key (check yourself only after you finish)

The planted issues in the sample are:

- Missing name: order 5004 (customer C104 appears only once, so it cannot be recovered; label as Unknown and document).
- Missing rating: order 5007 (valid, customer may not have rated); orders 5009 and 5019 have no delivery time or rating because they were cancelled (valid).
- Exact duplicate: order 5001. Conflicting duplicate: order 5014.
- Date format problem: order 5002 (03/01/2026 is ambiguous; the rest of the file uses year-month-day, and the period is Jan to Mar, so treat it as 3 January and document the assumption).
- City problems: delhi (5005), New Delhi (5024), Bangalore (5010).
- Payment problems: upi (5003), Credit card (5015), PhonePe (5024).
- Discount format problems: 0.15 (5004, 5012) vs percentage strings vs plain 0.
- Negative amount: order 5011.
- Final_Amount mismatch: order 5015 (expected 418, recorded 400).
- Delivery time outlier: order 5013 (150 minutes).
- Future date outside the period: order 5021.
- Pending order with a rating: order 5022.
- Business insight to find: order 5018 has a 40% discount, and its contribution margin is negative (about -228 INR) after delivery cost.
