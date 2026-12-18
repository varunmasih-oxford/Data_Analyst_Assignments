# Practice Set — Excel Functions (COUNT, SUM, AVERAGE, MAX & MIN)

### Dataset: Sales_Data

| Order_ID | Date       | Region | City      | Salesperson | Category    | Product | Quantity |  Sales | Profit |
| -------- | ---------- | ------ | --------- | ----------- | ----------- | ------- | -------: | -----: | -----: |
| 1001     | 01-01-2026 | North  | Delhi     | Amit        | Electronics | Laptop  |        2 | 120000 |  18000 |
| 1002     | 02-01-2026 | North  | Delhi     | Neha        | Furniture   | Chair   |        5 |  25000 |   5000 |
| 1003     | 03-01-2026 | West   | Mumbai    | Rahul       | Electronics | Mobile  |        4 |  80000 |  12000 |
| 1004     | 04-01-2026 | South  | Bangalore | Priya       | Electronics | Laptop  |        1 |  60000 |   9000 |
| 1005     | 05-01-2026 | East   | Kolkata   | Suresh      | Furniture   | Table   |        3 |  45000 |   7500 |
| 1006     | 06-01-2026 | North  | Noida     | Amit        | Electronics | Mobile  |        6 | 120000 |  18000 |
| 1007     | 07-01-2026 | West   | Pune      | Rahul       | Grocery     | Rice    |       20 |  20000 |   3000 |
| 1008     | 08-01-2026 | South  | Chennai   | Priya       | Grocery     | Oil     |       15 |  22500 |   3750 |
| 1009     | 09-01-2026 | East   | Kolkata   | Suresh      | Electronics | Laptop  |        2 | 120000 |  18000 |
| 1010     | 10-01-2026 | North  | Delhi     | Neha        | Grocery     | Rice    |       25 |  25000 |   4000 |
| 1011     | 11-01-2026 | West   | Mumbai    | Rahul       | Furniture   | Chair   |        8 |  40000 |   8000 |
| 1012     | 12-01-2026 | South  | Bangalore | Priya       | Electronics | Mobile  |        5 | 100000 |  15000 |
| 1013     | 13-01-2026 | East   | Patna     | Suresh      | Grocery     | Oil     |       10 |  15000 |   2500 |
| 1014     | 14-01-2026 | North  | Noida     | Amit        | Furniture   | Table   |        4 |  60000 |  10000 |
| 1015     | 15-01-2026 | West   | Pune      | Rahul       | Electronics | Laptop  |        3 | 180000 |  27000 |
| 1016     | 16-01-2026 | South  | Chennai   | Priya       | Furniture   | Chair   |        6 |  30000 |   6000 |
| 1017     | 17-01-2026 | East   | Patna     | Suresh      | Electronics | Mobile  |        7 | 140000 |  21000 |
| 1018     | 18-01-2026 | North  | Delhi     | Neha        | Grocery     | Oil     |       12 |  18000 |   3000 |
| 1019     | 19-01-2026 | West   | Mumbai    | Rahul       | Furniture   | Table   |        5 |  75000 |  12500 |
| 1020     | 20-01-2026 | South  | Bangalore | Priya       | Grocery     | Rice    |       30 |  30000 |   5000 |
| 1021     | 21-02-2026 | North  | Delhi     | Amit        | Electronics | Laptop  |        2 | 120000 |  18000 |
| 1022     | 22-02-2026 | North  | Noida     | Neha        | Furniture   | Chair   |       10 |  50000 |  10000 |
| 1023     | 23-02-2026 | West   | Mumbai    | Rahul       | Electronics | Mobile  |        3 |  60000 |   9000 |
| 1024     | 24-02-2026 | South  | Chennai   | Priya       | Electronics | Laptop  |        2 | 120000 |  18000 |
| 1025     | 25-02-2026 | East   | Kolkata   | Suresh      | Furniture   | Table   |        2 |  30000 |   5000 |
| 1026     | 26-02-2026 | North  | Delhi     | Amit        | Grocery     | Rice    |       40 |  40000 |   7000 |
| 1027     | 27-02-2026 | West   | Pune      | Rahul       | Electronics | Laptop  |        1 |  60000 |   9000 |
| 1028     | 28-02-2026 | South  | Bangalore | Priya       | Grocery     | Oil     |       20 |  30000 |   5000 |
| 1029     | 01-03-2026 | East   | Patna     | Suresh      | Electronics | Mobile  |        5 | 100000 |  15000 |
| 1030     | 02-03-2026 | North  | Noida     | Neha        | Furniture   | Table   |        3 |  45000 |   7500 |
| 1031     | 03-03-2026 | West   | Mumbai    | Rahul       | Grocery     | Rice    |       35 |  35000 |   6000 |
| 1032     | 04-03-2026 | South  | Chennai   | Priya       | Electronics | Mobile  |        8 | 160000 |  24000 |
| 1033     | 05-03-2026 | East   | Kolkata   | Suresh      | Grocery     | Oil     |       15 |  22500 |   3750 |
| 1034     | 06-03-2026 | North  | Delhi     | Amit        | Furniture   | Chair   |       12 |  60000 |  12000 |
| 1035     | 07-03-2026 | West   | Pune      | Rahul       | Electronics | Laptop  |        2 | 120000 |  18000 |
| 1036     | 08-03-2026 | South  | Bangalore | Priya       | Furniture   | Table   |        4 |  60000 |  10000 |
| 1037     | 09-03-2026 | East   | Patna     | Suresh      | Electronics | Mobile  |        6 | 120000 |  18000 |
| 1038     | 10-03-2026 | North  | Noida     | Neha        | Grocery     | Rice    |       30 |  30000 |   5000 |
| 1039     | 11-03-2026 | West   | Mumbai    | Rahul       | Furniture   | Chair   |        7 |  35000 |   7000 |
| 1040     | 12-03-2026 | South  | Chennai   | Priya       | Grocery     | Oil     |       25 |  37500 |   6250 |
| 1041     | 13-04-2026 | East   | Kolkata   | Suresh      | Electronics | Laptop  |        3 | 180000 |  27000 |
| 1042     | 14-04-2026 | North  | Delhi     | Amit        | Electronics | Mobile  |        8 | 160000 |  24000 |
| 1043     | 15-04-2026 | West   | Pune      | Rahul       | Grocery     | Rice    |       45 |  45000 |   8000 |
| 1044     | 16-04-2026 | South  | Bangalore | Priya       | Furniture   | Chair   |       10 |  50000 |  10000 |
| 1045     | 17-04-2026 | East   | Patna     | Suresh      | Grocery     | Oil     |       18 |  27000 |   4500 |
| 1046     | 18-04-2026 | North  | Noida     | Neha        | Electronics | Laptop  |        2 | 120000 |  18000 |
| 1047     | 19-04-2026 | West   | Mumbai    | Rahul       | Furniture   | Table   |        6 |  90000 |  15000 |
| 1048     | 20-04-2026 | South  | Chennai   | Priya       | Electronics | Mobile  |        9 | 180000 |  27000 |
| 1049     | 21-04-2026 | East   | Kolkata   | Suresh      | Furniture   | Chair   |        8 |  40000 |   8000 |
| 1050     | 22-04-2026 | North  | Delhi     | Amit        | Grocery     | Rice    |       50 |  50000 |   9000 |

---

## Level 1 — Basic Functions

1. **Count Total Orders**
   - Count of Order_ID
   - Function: COUNT

2. **Count Non-Empty Salesperson Names**
   - Salesperson
   - Count of non-empty cells
   - Function: COUNTA

3. **Total Sales**
   - Sum of Sales
   - Function: SUM

4. **Average Sales**
   - Average Sales
   - Function: AVERAGE

5. **Highest Sale**
   - Maximum Sales
   - Function: MAX

6. **Lowest Sale**
   - Minimum Sales
   - Function: MIN

## Level 2 — Single Criteria Functions

7. **Count Orders from North Region**
   - Region
   - Number of Orders
   - Function: COUNTIF

8. **Count Electronics Orders**
   - Category
   - Number of Orders
   - Function: COUNTIF

9. **Count Orders Handled by Amit**
   - Salesperson
   - Number of Orders
   - Function: COUNTIF

10. **Sales from North Region**
    - Region
    - Total Sales
    - Function: SUMIF

11. **Profit from Electronics Category**
    - Category
    - Total Profit
    - Function: SUMIF

12. **Quantity Sold for Laptop**
    - Product
    - Total Quantity
    - Function: SUMIF

13. **Average Sales in West Region**
    - Region
    - Average Sales
    - Function: AVERAGEIF

14. **Average Profit for Furniture**
    - Category
    - Average Profit
    - Function: AVERAGEIF

15. **Highest Sale in North Region**
    - Region
    - Maximum Sales
    - Function: MAXIFS

16. **Lowest Sale in Electronics**
    - Category
    - Minimum Sales
    - Function: MINIFS

## Level 3 — Multiple Criteria Functions

17. **Count North Region Electronics Orders**
    - Region
    - Category
    - Number of Orders
    - Function: COUNTIFS

18. **Count Orders by Amit in North Region**
    - Salesperson
    - Region
    - Number of Orders
    - Function: COUNTIFS

19. **Count Laptop Orders in East Region**
    - Product
    - Region
    - Number of Orders
    - Function: COUNTIFS

20. **Total Sales by Amit in North Region**
    - Salesperson
    - Region
    - Total Sales
    - Function: SUMIFS

21. **Total Profit from Electronics in South Region**
    - Category
    - Region
    - Total Profit
    - Function: SUMIFS

22. **Total Quantity of Rice Sold in West Region**
    - Product
    - Region
    - Total Quantity
    - Function: SUMIFS

23. **Average Sales of Amit in North Region**
    - Salesperson
    - Region
    - Average Sales
    - Function: AVERAGEIFS

24. **Average Profit from Electronics in East Region**
    - Category
    - Region
    - Average Profit
    - Function: AVERAGEIFS

25. **Highest Sales by Amit in North Region**
    - Salesperson
    - Region
    - Maximum Sales
    - Function: MAXIFS

26. **Lowest Profit from Furniture in West Region**
    - Category
    - Region
    - Minimum Profit
    - Function: MINIFS

## Level 4 — Business Reports

27. **Salesperson Performance Report**
    - Salesperson
    - Total Orders
    - Total Sales
    - Average Sales
    - Highest Sale
    - Lowest Sale
    - Functions: COUNTIF, SUMIF, AVERAGEIF, MAXIFS, MINIFS

28. **Region Performance Report**
    - Region
    - Order Count
    - Total Sales
    - Total Profit
    - Average Sales
    - Highest Sale
    - Lowest Sale
    - Functions: COUNTIF, SUMIF, AVERAGEIF, MAXIFS, MINIFS

29. **Category Performance Report**
    - Category
    - Number of Orders
    - Total Sales
    - Total Profit
    - Average Sales
    - Highest Sale
    - Lowest Sale
    - Functions: COUNTIF, SUMIF, AVERAGEIF, MAXIFS, MINIFS

30. **Product Performance Report**
    - Product
    - Total Orders
    - Total Quantity
    - Total Sales
    - Average Sales
    - Highest Sale
    - Lowest Sale
    - Functions: COUNTIF, SUMIF, AVERAGEIF, MAXIFS, MINIFS

31. **City Performance Report**
    - City
    - Number of Orders
    - Total Sales
    - Total Profit
    - Average Sales
    - Functions: COUNTIF, SUMIF, AVERAGEIF

## Level 5 — Advanced Excel Function Practice

32. **Count High-Value Orders**
    - Count orders where Sales are greater than ₹100,000.
    - Function: COUNTIF

33. **Count Orders Within a Sales Range**
    - Count orders where Sales are between ₹50,000 and ₹150,000.
    - Function: COUNTIFS

34. **Sales Above Target**
    - Calculate total Sales where Sales are greater than ₹100,000.
    - Function: SUMIF

35. **Sales Between Two Dates**
    - Calculate total Sales between 01-Feb-2026 and 31-Mar-2026.
    - Function: SUMIFS

36. **Average High-Value Orders**
    - Calculate average Sales where Sales are greater than ₹100,000.
    - Function: AVERAGEIF

37. **Average Sales for a Specific Period**
    - Calculate average Sales for February 2026.
    - Function: AVERAGEIFS

38. **Highest Sale Above ₹100,000**
    - Find the highest Sales value where Sales are greater than ₹100,000.
    - Function: MAXIFS

39. **Lowest Sale Above ₹50,000**
    - Find the lowest Sales value where Sales are greater than ₹50,000.
    - Function: MINIFS

40. **Highest Profit in Electronics During February**
    - Category = Electronics
    - Date = February 2026
    - Find maximum Profit.
    - Function: MAXIFS

41. **Lowest Quantity Sold by a Salesperson**
    - Salesperson = Rahul
    - Find minimum Quantity.
    - Function: MINIFS

42. **Region-wise Sales Contribution**
    - Calculate each Region's Sales.
    - Calculate total company Sales.
    - Calculate each Region's percentage contribution.
    - Functions: SUMIF, SUM

43. **Salesperson Target Achievement**
    - Salesperson
    - Total Sales
    - Target = ₹300,000
    - Achievement %
    - Status (Achieved / Not Achieved)
    - Functions: SUMIF, IF

44. **Category-wise Profitability**
    - Category
    - Total Sales
    - Total Profit
    - Profit Margin %
    - Highest Profit
    - Lowest Profit
    - Functions: SUMIF, MAXIFS, MINIFS

45. **Top Salesperson in Each Region**
    - Region
    - Salesperson
    - Total Sales
    - Identify the highest-performing salesperson in each Region.
    - Functions: SUMIFS, MAX, MAXIFS, INDEX, MATCH

