# Power BI DAX Practical Assignment – Business Sales Dataset

# 2. Business Sales Dataset

Save the following data as:

`business_sales_dataset.csv`

```csv
Order_ID,Order_Date,Region,City,Salesperson,Industry,Customer_Type,Product_Category,Product,Sales,Cost,Profit,Units_Sold,Discount_%,Customer_Rating,Delivery_Days,Return_%
ORD001,2026-01-05,North,Delhi,Rahul,Retail,New,Software,CRM Basic,85000,51000,34000,5,8,4.5,3,2
ORD002,2026-01-07,North,Noida,Priya,Education,Existing,Software,CRM Pro,125000,70000,55000,7,10,4.2,4,3
ORD003,2026-01-09,West,Mumbai,Amit,Healthcare,New,Hardware,POS System,95000,62000,33000,4,5,4.6,5,2
ORD004,2026-01-12,South,Bangalore,Neha,IT,Existing,Software,Analytics Pro,145000,80000,65000,8,12,4.7,3,1
ORD005,2026-01-15,East,Kolkata,Vikas,Retail,Existing,Services,Consulting,110000,65000,45000,2,5,4.1,7,4
ORD006,2026-01-18,North,Gurgaon,Rahul,Manufacturing,New,Hardware,Barcode Scanner,72000,48000,24000,6,7,4.3,4,3
ORD007,2026-01-21,West,Pune,Amit,Education,New,Software,LMS Basic,90000,54000,36000,10,10,4.4,3,2
ORD008,2026-01-24,South,Chennai,Neha,Healthcare,Existing,Services,Training,75000,42000,33000,3,4,4.8,6,1
ORD009,2026-01-27,East,Bhubaneswar,Vikas,IT,New,Software,Cloud Pro,135000,76000,59000,6,9,4.5,4,2
ORD010,2026-01-30,North,Delhi,Priya,Retail,Existing,Hardware,POS System,105000,68000,37000,5,6,4.0,5,4
ORD011,2026-02-03,West,Mumbai,Amit,IT,Existing,Software,Analytics Pro,160000,88000,72000,9,8,4.8,3,1
ORD012,2026-02-06,South,Bangalore,Neha,Manufacturing,New,Hardware,Barcode Scanner,80000,53000,27000,7,10,4.2,5,3
ORD013,2026-02-09,North,Noida,Rahul,Education,Existing,Services,Training,95000,55000,40000,4,5,4.6,6,2
ORD014,2026-02-12,East,Kolkata,Vikas,Healthcare,New,Software,CRM Pro,120000,69000,51000,6,11,4.3,4,3
ORD015,2026-02-15,West,Pune,Priya,Retail,New,Hardware,POS System,98000,64000,34000,5,7,4.1,5,4
ORD016,2026-02-18,South,Chennai,Neha,Education,Existing,Software,LMS Basic,87000,51000,36000,8,8,4.7,3,2
ORD017,2026-02-21,North,Gurgaon,Rahul,IT,New,Services,Consulting,150000,90000,60000,2,6,4.5,8,2
ORD018,2026-02-24,East,Bhubaneswar,Vikas,Manufacturing,Existing,Hardware,Barcode Scanner,76000,50000,26000,6,9,4.0,5,4
ORD019,2026-02-27,West,Mumbai,Amit,Healthcare,Existing,Software,Cloud Pro,140000,78000,62000,7,8,4.6,4,2
ORD020,2026-02-28,South,Bangalore,Neha,Retail,New,Services,Consulting,118000,70000,48000,2,5,4.2,7,3
ORD021,2026-03-03,North,Delhi,Priya,IT,Existing,Software,Analytics Pro,175000,95000,80000,10,10,4.9,3,1
ORD022,2026-03-06,East,Kolkata,Vikas,Education,New,Software,LMS Basic,92000,56000,36000,9,12,4.3,4,3
ORD023,2026-03-09,West,Pune,Amit,Manufacturing,Existing,Hardware,POS System,112000,73000,39000,5,6,4.4,5,3
ORD024,2026-03-12,South,Chennai,Neha,Healthcare,New,Services,Training,82000,46000,36000,4,5,4.7,6,1
ORD025,2026-03-15,North,Noida,Rahul,Retail,Existing,Software,CRM Basic,88000,53000,35000,5,8,4.0,3,3
ORD026,2026-03-18,East,Bhubaneswar,Vikas,IT,New,Software,Cloud Pro,155000,87000,68000,8,9,4.6,4,2
ORD027,2026-03-21,West,Mumbai,Priya,Education,Existing,Services,Training,100000,58000,42000,4,6,4.5,7,2
ORD028,2026-03-24,South,Bangalore,Neha,Manufacturing,New,Hardware,Barcode Scanner,85000,57000,28000,8,8,4.1,5,4
ORD029,2026-03-27,North,Gurgaon,Rahul,Healthcare,Existing,Software,CRM Pro,130000,74000,56000,7,10,4.4,4,2
ORD030,2026-03-30,East,Kolkata,Vikas,Retail,New,Hardware,POS System,102000,66000,36000,5,5,4.2,5,3
ORD031,2026-04-03,West,Pune,Amit,IT,Existing,Software,Analytics Pro,168000,92000,76000,9,8,4.8,3,1
ORD032,2026-04-06,South,Chennai,Neha,Education,New,Software,LMS Basic,94000,57000,37000,10,10,4.5,3,2
ORD033,2026-04-09,North,Delhi,Priya,Manufacturing,Existing,Hardware,Barcode Scanner,78000,52000,26000,6,7,4.0,5,4
ORD034,2026-04-12,East,Bhubaneswar,Vikas,Healthcare,New,Services,Consulting,125000,74000,51000,2,6,4.6,8,2
ORD035,2026-04-15,West,Mumbai,Amit,Retail,Existing,Software,CRM Basic,99000,59000,40000,6,9,4.3,3,3
ORD036,2026-04-18,South,Bangalore,Neha,IT,New,Software,Cloud Pro,148000,82000,66000,7,10,4.7,4,1
ORD037,2026-04-21,North,Noida,Rahul,Education,Existing,Services,Training,97000,56000,41000,4,5,4.4,6,2
ORD038,2026-04-24,East,Kolkata,Vikas,Manufacturing,New,Hardware,POS System,108000,71000,37000,5,8,4.1,5,3
ORD039,2026-04-27,West,Pune,Priya,Healthcare,Existing,Software,CRM Pro,138000,79000,59000,7,9,4.5,4,2
ORD040,2026-04-30,South,Chennai,Neha,Retail,New,Services,Consulting,122000,72000,50000,2,6,4.3,7,3
ORD041,2026-05-03,North,Delhi,Priya,IT,Existing,Software,Analytics Pro,182000,99000,83000,11,8,4.9,3,1
ORD042,2026-05-06,East,Kolkata,Vikas,Education,New,Software,LMS Basic,96000,58000,38000,10,11,4.2,4,3
ORD043,2026-05-09,West,Mumbai,Amit,Manufacturing,Existing,Hardware,Barcode Scanner,82000,55000,27000,7,7,4.3,5,3
ORD044,2026-05-12,South,Bangalore,Neha,Healthcare,New,Services,Training,88000,49000,39000,4,4,4.8,6,1
ORD045,2026-05-15,North,Gurgaon,Rahul,Retail,Existing,Software,CRM Basic,93000,56000,37000,6,9,4.1,3,3
ORD046,2026-05-18,East,Bhubaneswar,Vikas,IT,New,Software,Cloud Pro,162000,90000,72000,8,8,4.7,4,2
ORD047,2026-05-21,West,Pune,Priya,Education,Existing,Services,Training,103000,60000,43000,5,5,4.6,6,2
ORD048,2026-05-24,South,Chennai,Neha,Manufacturing,New,Hardware,POS System,115000,75000,40000,6,7,4.2,5,3
ORD049,2026-05-27,North,Noida,Rahul,Healthcare,Existing,Software,CRM Pro,135000,77000,58000,7,10,4.5,4,2
ORD050,2026-05-30,East,Kolkata,Vikas,Retail,New,Hardware,Barcode Scanner,79000,52000,27000,6,6,4.0,5,4
````

## 1. Text Functions – Practical Questions

1. Combine Region and City into a single column separated by a hyphen.
2. Extract the first three characters of each Salesperson name.
3. Extract the last three characters of each Order_ID.
4. Extract two characters from the middle of each Order_ID.
5. Calculate the number of characters in each Product name.
6. Convert all Region names into uppercase.
7. Convert all Product names into lowercase.
8. Remove unnecessary leading and trailing spaces from Product names.
9. Replace the first three characters of every Order_ID with "NEW".
10. Replace "North" with "N" in the Region column.
11. Find the position of the letter "a" in each Salesperson name (case-insensitive).
12. Find the position of the letter "a" in each Salesperson name (case-sensitive).
13. Display Sales values in Indian currency format.
14. Convert formatted Sales values back into numeric values.

## 2. Date & Time Functions – Practical Questions

1. Display the current date.
2. Display the current date and time.
3. Create a fixed date representing 1 January 2026.
4. Extract the year from each order date.
5. Extract the month number from each order date.
6. Extract the day from each order date.
7. Extract the current hour.
8. Extract the current minute.
9. Extract the current second.
10. Identify the weekday number for each order.
11. Calculate the week number of each order.
12. Calculate the number of days between each order date and today.
13. Calculate the date three months after each order date.
14. Find the last date of each order's month.
15. Create a date table covering 1 January 2026 to 31 December 2026.
16. Automatically generate a date table based on the available dates in the dataset.

## 3. Aggregation Functions – Practical Questions

1. Calculate the total sales generated by the company.
2. Calculate the average sales per order.
3. Find the minimum sales value.
4. Find the maximum sales value.
5. Count the number of numeric sales records.
6. Count all non-empty salesperson records.
7. Count the number of blank customer rating records.
8. Calculate the total number of orders.
9. Calculate the number of unique cities where the company operates.
10. Multiply all values in the Units_Sold column.
11. Calculate the average customer rating.

## 4. Iterator Aggregation Functions – Practical Questions

1. Calculate total profit by subtracting Cost from Sales for every order and adding the results.
2. Calculate the average order value by evaluating each order individually.
3. Find the lowest profit margin among all orders.
4. Find the highest profit margin among all orders.
5. Count the number of orders where sales are greater than ₹1,00,000.

## 5. Final Dashboard Challenge

Create a Business Sales Performance Dashboard containing:

1. Total Sales
2. Total Profit
3. Average Sales
4. Maximum Sales
5. Minimum Sales
6. Total Orders
7. Unique Cities
8. Average Profit Margin
9. Monthly Sales Trend
10. Sales by Region
11. Sales by Product
12. Salesperson Performance
13. Customer Rating Analysis
14. Monthly Order Analysis
15. Profit Margin Analysis
