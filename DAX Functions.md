# **DAX Functions – Student Learning Notes**

## **Chapter 6: Lookup & Relationship Functions and Table Manipulation Functions**

**Objective:** Learn 19 important DAX functions with simple explanations, common datasets, examples, outputs and practice questions.

We will use one common Sales Dataset throughout this chapter so that students can understand each function easily.

# **1. Common Dataset**

First, create the following four tables in Power BI.

### **Table 1: Customers**

| CustomerID | CustomerName | City      |
| ---------- | ------------ | --------- |
| C101       | Amit         | Mumbai    |
| C102       | Priya        | Pune      |
| C103       | Rahul        | Delhi     |
| C104       | Sneha        | Mumbai    |
| C105       | Neha         | Bangalore |
| C106       | Karan        | Pune      |

### **Table 2: Products**

| ProductID | ProductName | Category    | Price |
| --------- | ----------- | ----------- | ----- |
| P101      | Laptop      | Electronics | 55000 |
| P102      | Mouse       | Accessories | 500   |
| P103      | Keyboard    | Accessories | 1200  |
| P104      | Monitor     | Electronics | 15000 |
| P105      | Chair       | Furniture   | 8000  |
| P106      | Table       | Furniture   | 12000 |

### **Table 3: Sales**

| SaleID | Date       | CustomerID | ProductID | Quantity | SalesAmount |
| ------ | ---------- | ---------- | --------- | -------- | ----------- |
| S001   | 2026-01-05 | C101       | P101      | 1        | 55000       |
| S002   | 2026-01-08 | C102       | P102      | 2        | 1000        |
| S003   | 2026-01-12 | C103       | P103      | 3        | 3600        |
| S004   | 2026-02-05 | C101       | P104      | 2        | 30000       |
| S005   | 2026-02-10 | C104       | P105      | 1        | 8000        |
| S006   | 2026-02-15 | C105       | P101      | 1        | 55000       |
| S007   | 2026-03-03 | C102       | P106      | 2        | 24000       |
| S008   | 2026-03-10 | C103       | P102      | 5        | 2500        |
| S009   | 2026-03-15 | C106       | P103      | 2        | 2400        |
| S010   | 2026-03-20 | C104       | P104      | 1        | 15000       |
| S011   | 2026-04-05 | C105       | P105      | 2        | 16000       |
| S012   | 2026-04-12 | C106       | P106      | 1        | 12000       |

### **Table 4: Calendar**

Create a calculated table:

```
Calendar =
CALENDAR(
    DATE(2026,1,1),
    DATE(2026,12,31)
)
```

Add columns:

```
Year = YEAR(Calendar[Date])
```

```
Month = FORMAT(Calendar[Date], "MMMM")
```

```
MonthNumber = MONTH(Calendar[Date])
```

### **Create Relationships**

[Understanding Data Modeling in Power BI: Joins, Relationships, and Schemas Explained - DEV Community](https://images.openai.com/static-rsc-4/TFIDE61EAdoRg2i8MLyzzRpHoVsXUeXs91BnETpA5D_mfgOugnD9QiSsjcKktayRhEgfA7mBtBf-Ss7VNirJEEZQYZCVRIeSGqcbxgs8UgHjKT-W2brfoCoRhBPvz9B1i7ap7wrceiGwlmOAEtMu6b_YO1fDFLCDw61jyT1Bazs?purpose=inline)

[dev.to](https://dev.to/abdihamid_idris_5b327e49e/-understanding-data-modeling-in-power-bi-joins-relationships-and-schemas-explained--337b?utm_source=chatgpt.com)

| One Table | Many Table | Column     |
| --------- | ---------- | ---------- |
| Customers | Sales      | CustomerID |
| Products  | Sales      | ProductID  |
| Calendar  | Sales      | Date       |

Set relationships to One-to-Many (1:\*), with single-direction filtering.

### **Basic Measures**

```
Total Sales =
SUM(Sales[SalesAmount])
```

```
Total Quantity =
SUM(Sales[Quantity])
```

```
Total Orders =
COUNTROWS(Sales)
```

Expected Total Sales: **₹2,24,500**

# **2. Lookup and Relationship Functions**

These functions help us retrieve data from related tables and manage relationships.

## **1. RELATED()**

**Meaning:** Fetch a value from another related table.

**Question:** Fetch Customer Name into the Sales table.

**DAX Formula:**

```
Customer Name =
RELATED(Customers[CustomerName])
```

**Expected Output:**

| SaleID | CustomerID | Customer Name |
| ------ | ---------- | ------------- |
| S001   | C101       | Amit          |
| S002   | C102       | Priya         |
| S003   | C103       | Rahul         |
| S004   | C101       | Amit          |

**Explanation:**

- Sales is the current table.
- Customers is the related table.
- CustomerID is used to identify the matching customer.
- RELATED returns CustomerName.

**Practice Question:** Fetch ProductName into the Sales table.

**Answer:**

```
Product Name =
RELATED(Products[ProductName])
```

## **2. RELATEDTABLE()**

**Meaning:** Return all matching records from another related table.

**Question:** Count how many sales transactions each customer has made.

**DAX Formula:**

```
Number of Sales =
COUNTROWS(
    RELATEDTABLE(Sales)
)
```

Create this calculated column in Customers.

**Expected Output:**

| CustomerName | Number of Sales |
| ------------ | --------------- |
| Amit         | 2               |
| Priya        | 2               |
| Rahul        | 2               |
| Sneha        | 2               |
| Neha         | 2               |
| Karan        | 2               |

**Explanation:**

- RELATEDTABLE finds all sales records for each customer.
- COUNTROWS counts the matching records.

**Practice Question:** Calculate total quantity purchased by each customer.

**Answer:**

```
Customer Quantity =
SUMX(
    RELATEDTABLE(Sales),
    Sales[Quantity]
)
```

## **3. LOOKUPVALUE()**

**Meaning:** Find a matching value using a search condition.

**Question:** Fetch the Customer City into the Sales table.

**DAX Formula:**

```
Customer City =
LOOKUPVALUE(
    Customers[City],
    Customers[CustomerID],
    Sales[CustomerID]
)
```

**Expected Output:**

| SaleID | CustomerID | Customer City |
| ------ | ---------- | ------------- |
| S001   | C101       | Mumbai        |
| S002   | C102       | Pune          |
| S003   | C103       | Delhi         |
| S004   | C101       | Mumbai        |

**Explanation:**

1. Search CustomerID in Customers.
2. Match it with Sales[CustomerID].
3. Return the corresponding City.

**Practice Question:** Fetch Product Category into Sales.

**Answer:**

```
Product Category =
LOOKUPVALUE(
    Products[Category],
    Products[ProductID],
    Sales[ProductID]
)
```

## **4. USERELATIONSHIP()**

**Meaning:** Temporarily activate an inactive relationship.

**Example:** A Sales table contains two date columns:

- OrderDate
- DeliveryDate

We want to calculate sales using DeliveryDate.

First, create an inactive relationship between:

`Calendar[Date]` and `Sales[DeliveryDate]`

Keep the OrderDate relationship active.

**Question:** Calculate sales based on DeliveryDate.

**DAX Formula:**

```
Sales By Delivery Date =
CALCULATE(
    [Total Sales],
    USERELATIONSHIP(
        Calendar[Date],
        Sales[DeliveryDate]
    )
)
```

**Explanation:**

USERELATIONSHIP activates the inactive DeliveryDate relationship for this calculation.

**Practice Question:** Calculate order count using DeliveryDate.

**Answer:**

```
Orders By Delivery Date =
CALCULATE(
    [Total Orders],
    USERELATIONSHIP(
        Calendar[Date],
        Sales[DeliveryDate]
    )
)
```

## **5. CROSSFILTER()**

**Meaning:** Temporarily change the filtering direction of a relationship.

**Question:** Enable bidirectional filtering between Customers and Sales.

**DAX Formula:**

```
Customer Count =
CALCULATE(
    DISTINCTCOUNT(Customers[CustomerID]),
    CROSSFILTER(
        Customers[CustomerID],
        Sales[CustomerID],
        BOTH
    )
)
```

**Explanation:**

Normally, filters flow from Customers to Sales.

BOTH allows filters to flow in both directions for this calculation.

**Practice Question:** Temporarily disable the relationship between Customers and Sales.

**Answer:**

```
Sales Without Customer Filter =
CALCULATE(
    [Total Sales],
    CROSSFILTER(
        Customers[CustomerID],
        Sales[CustomerID],
        NONE
    )
)
```

## **6. TREATAS()**

**Meaning:** Create a virtual relationship between two tables without creating a physical relationship.

**Question:** Calculate sales for selected customers from a disconnected table.

First, create a disconnected table:

```
SelectedCustomers =
DATATABLE(
    "CustomerID", STRING,
    {
        {"C101"},
        {"C103"},
        {"C105"}
    }
)
```

Now create a measure:

```
Selected Customer Sales =
CALCULATE(
    [Total Sales],
    TREATAS(
        VALUES(SelectedCustomers[CustomerID]),
        Sales[CustomerID]
    )
)
```

**Expected Output:**

| CustomerID | Sales      |
| ---------- | ---------- |
| C101       | 85000      |
| C103       | 6100       |
| C105       | 71000      |
| **Total**  | **162100** |

**Explanation:**

TREATAS applies the selected CustomerIDs as filters on Sales without requiring a physical relationship.

**Practice Question:** Calculate sales for selected product categories using a disconnected category table.

**Answer:**

```
SelectedCategory =
DATATABLE(
    "Category", STRING,
    {
        {"Electronics"},
        {"Furniture"}
    }
)
```

```
Selected Category Sales =
CALCULATE(
    [Total Sales],
    TREATAS(
        VALUES(SelectedCategory[Category]),
        Products[Category]
    )
)
```

# **3. Table Manipulation Functions**

These functions help us create new tables, select columns, group records and perform table operations.

## **7. ADDCOLUMNS()**

**Meaning:** Add new calculated columns to a table expression.

**Question:** Calculate GST at 18% and the final amount.

**DAX Formula:**

```
SalesWithGST =
ADDCOLUMNS(
    Sales,
    "GST",
    Sales[SalesAmount] * 18 / 100,
    "Final Amount",
    Sales[SalesAmount] * 1.18
)
```

**Expected Output:**

| SaleID | SalesAmount | GST  | Final Amount |
| ------ | ----------- | ---- | ------------ |
| S001   | 55000       | 9900 | 64900        |
| S002   | 1000        | 180  | 1180         |
| S003   | 3600        | 648  | 4248         |

**Explanation:**

- ADDCOLUMNS takes Sales as the source table.
- GST calculates 18% of sales.
- Final Amount adds GST to sales.
- The original Sales table is not changed.

**Practice Question:** Calculate a 10% discount and final amount.

**Answer:**

```
SalesAfterDiscount =
ADDCOLUMNS(
    Sales,
    "Discount",
    Sales[SalesAmount] * 0.10,
    "Final Amount",
    Sales[SalesAmount] * 0.90
)
```

## **8. SELECTCOLUMNS()**

**Meaning:** Select specific columns and create a new table.

**Question:** Create a table containing only SaleID, CustomerID and SalesAmount.

**DAX Formula:**

```
SalesSummary =
SELECTCOLUMNS(
    Sales,
    "Order ID", Sales[SaleID],
    "Customer ID", Sales[CustomerID],
    "Revenue", Sales[SalesAmount]
)
```

**Expected Output:**

| Order ID | Customer ID | Revenue |
| -------- | ----------- | ------- |
| S001     | C101        | 55000   |
| S002     | C102        | 1000    |
| S003     | C103        | 3600    |

**Explanation:**

SELECTCOLUMNS selects only the required columns and allows us to rename them.

**Practice Question:** Create a table containing ProductName and Category.

**Answer:**

```
ProductSummary =
SELECTCOLUMNS(
    Products,
    "Product", Products[ProductName],
    "Category", Products[Category]
)
```

## **9. SUMMARIZE()**

**Meaning:** Group records and calculate summary values.

Similar to SQL GROUP BY.

**Question:** Calculate total sales for each customer.

**DAX Formula:**

```
CustomerSales =
SUMMARIZE(
    Sales,
    Sales[CustomerID],
    "Total Sales",
    SUM(Sales[SalesAmount])
)
```

**Expected Output:**

| CustomerID | Total Sales |
| ---------- | ----------- |
| C101       | 85000       |
| C102       | 25000       |
| C103       | 6100        |
| C104       | 23000       |
| C105       | 71000       |
| C106       | 14400       |

**Explanation:**

1. SUMMARIZE takes Sales as the source.
2. Groups records by CustomerID.
3. SUM calculates sales for each customer.

**Practice Question:** Calculate total sales for each ProductID.

**Answer:**

```
ProductSales =
SUMMARIZE(
    Sales,
    Sales[ProductID],
    "Total Sales",
    SUM(Sales[SalesAmount])
)
```

## **10. SUMMARIZECOLUMNS()**

**Meaning:** Create a summarized table using one or more grouping columns.

**Question:** Calculate sales by customer city.

**DAX Formula:**

```
CitySales =
SUMMARIZECOLUMNS(
    Customers[City],
    "Total Sales",
    [Total Sales]
)
```

**Expected Output:**

| City      | Total Sales |
| --------- | ----------- |
| Mumbai    | 108000      |
| Pune      | 39400       |
| Delhi     | 6100        |
| Bangalore | 71000       |

**Explanation:**

- Groups sales by City.
- Uses the relationship between Customers and Sales.
- Calculates Total Sales for each city.

**Practice Question:** Calculate sales by Product Category.

**Answer:**

```
CategorySales =
SUMMARIZECOLUMNS(
    Products[Category],
    "Total Sales",
    [Total Sales]
)
```

## **11. GROUPBY()**

**Meaning:** Group records and perform calculations using CURRENTGROUP().

**Question:** Calculate total profit for each customer, assuming a 20% profit margin.

**DAX Formula:**

```
CustomerProfit =
GROUPBY(
    ADDCOLUMNS(
        Sales,
        "Profit",
        Sales[SalesAmount] * 0.20
    ),
    Sales[CustomerID],
    "Total Profit",
    SUMX(
        CURRENTGROUP(),
        [Profit]
    )
)
```

**Expected Output:**

| CustomerID | Total Profit |
| ---------- | ------------ |
| C101       | 17000        |
| C102       | 5000         |
| C103       | 1220         |
| C104       | 4600         |
| C105       | 14200        |
| C106       | 2880         |

**Explanation:**

- ADDCOLUMNS calculates profit.
- GROUPBY groups records by CustomerID.
- CURRENTGROUP returns records belonging to the current group.
- SUMX calculates total profit.

**Practice Question:** Calculate total quantity by ProductID.

**Answer:**

```
ProductQuantity =
GROUPBY(
    Sales,
    Sales[ProductID],
    "Total Quantity",
    SUMX(
        CURRENTGROUP(),
        Sales[Quantity]
    )
)
```

## **12. TOPN()**

**Meaning:** Return the top N records based on a value.

**Question:** Find the top 3 customers by sales.

**DAX Formula:**

```
Top3Customers =
TOPN(
    3,
    SUMMARIZE(
        Sales,
        Sales[CustomerID],
        "Total Sales",
        SUM(Sales[SalesAmount])
    ),
    [Total Sales],
    DESC
)
```

**Expected Output:**

| CustomerID | Total Sales |
| ---------- | ----------- |
| C101       | 85000       |
| C105       | 71000       |
| C104       | 23000       |

**Explanation:**

- SUMMARIZE groups sales by customer.
- TOPN returns the three highest sales values.
- DESC means highest to lowest.

**Practice Question:** Find the top 2 products by sales.

**Answer:**

```
Top2Products =
TOPN(
    2,
    SUMMARIZE(
        Sales,
        Sales[ProductID],
        "Total Sales",
        SUM(Sales[SalesAmount])
    ),
    [Total Sales],
    DESC
)
```

## **13. UNION()**

**Meaning:** Combine rows from two or more tables.

Similar to SQL UNION ALL.

**Question:** Combine two customer tables.

First create two tables:

```
Customers_A =
DATATABLE(
    "CustomerID", STRING,
    "CustomerName", STRING,
    {
        {"C101", "Amit"},
        {"C102", "Priya"}
    }
)
```

```
Customers_B =
DATATABLE(
    "CustomerID", STRING,
    "CustomerName", STRING,
    {
        {"C103", "Rahul"},
        {"C104", "Sneha"}
    }
)
```

Combine:

```
AllCustomers =
UNION(
    Customers_A,
    Customers_B
)
```

**Expected Output:**

| CustomerID | CustomerName |
| ---------- | ------------ |
| C101       | Amit         |
| C102       | Priya        |
| C103       | Rahul        |
| C104       | Sneha        |

**Explanation:**

UNION combines rows from both tables. Both tables must have the same number of columns and compatible data types. Duplicate rows are retained.

**Practice Question:** Combine January and February sales tables.

**Answer:**

```
AllSales =
UNION(
    Sales_January,
    Sales_February
)
```

## **14. INTERSECT()**

**Meaning:** Find common records between two tables.

**Question:** Find customers who purchased in both January and February.

First create January customers:

```
JanuaryCustomers =
CALCULATETABLE(
    VALUES(Sales[CustomerID]),
    MONTH(Sales[Date]) = 1
)
```

Create February customers:

```
FebruaryCustomers =
CALCULATETABLE(
    VALUES(Sales[CustomerID]),
    MONTH(Sales[Date]) = 2
)
```

Find common customers:

```
CommonCustomers =
INTERSECT(
    JanuaryCustomers,
    FebruaryCustomers
)
```

**Expected Output:**

| CustomerID |
| ---------- |
| C101       |

**Explanation:**

- January customers: C101, C102, C103.
- February customers: C101, C104, C105.
- C101 is common to both months.

**Practice Question:** Find products sold in both January and March.

**Answer:**

```
JanuaryProducts =
CALCULATETABLE(
    VALUES(Sales[ProductID]),
    MONTH(Sales[Date]) = 1
)
```

```
MarchProducts =
CALCULATETABLE(
    VALUES(Sales[ProductID]),
    MONTH(Sales[Date]) = 3
)
```

```
CommonProducts =
INTERSECT(
    JanuaryProducts,
    MarchProducts
)
```

## **15. EXCEPT()**

**Meaning:** Find records present in the first table but missing from the second table.

**Question:** Find customers who purchased in January but not February.

**DAX Formula:**

```
JanuaryOnlyCustomers =
EXCEPT(
    JanuaryCustomers,
    FebruaryCustomers
)
```

**Expected Output:**

| CustomerID |
| ---------- |
| C102       |
| C103       |

**Explanation:**

January has C101, C102 and C103.

February has C101, C104 and C105.

EXCEPT returns customers who purchased in January but not February.

**Practice Question:** Find customers who purchased in February but not January.

**Answer:**

```
FebruaryOnlyCustomers =
EXCEPT(
    FebruaryCustomers,
    JanuaryCustomers
)
```

## **16. CROSSJOIN()**

**Meaning:** Create all possible combinations between two tables.

**Question:** Create combinations of Product Categories and Customer Segments.

First create Category table:

```
CategoryList =
DISTINCT(Products[Category])
```

Create Segment table:

```
SegmentList =
DISTINCT(Customers[Segment])
```

Now use:

```
CategorySegment =
CROSSJOIN(
    CategoryList,
    SegmentList
)
```

**Expected Output:**

| Category    | Segment     |
| ----------- | ----------- |
| Electronics | Consumer    |
| Electronics | Corporate   |
| Electronics | Home Office |
| Accessories | Consumer    |
| Accessories | Corporate   |
| Accessories | Home Office |
| Furniture   | Consumer    |
| Furniture   | Corporate   |
| Furniture   | Home Office |

**Explanation:**

There are 3 categories and 3 segments.

Total combinations:

\\[ 3 \times 3 = 9 \\]

**Practice Question:** Create all combinations of customers and products.

**Answer:**

```
ProductCustomer =
CROSSJOIN(
    VALUES(Products[ProductName]),
    VALUES(Customers[CustomerName])
)
```

Expected rows: 6 × 6 = 36.

## **17. GENERATESERIES()**

**Meaning:** Generate a sequence of numbers.

**Question:** Create numbers from 1 to 10.

**DAX Formula:**

```
NumberSeries =
GENERATESERIES(
    1,
    10,
    1
)
```

**Expected Output:**

| Value |
| ----- |
| 1     |
| 2     |
| 3     |
| 4     |
| 5     |
| 6     |
| 7     |
| 8     |
| 9     |
| 10    |

**Explanation:**

- First value: 1
- Last value: 10
- Increment: 1

**Practice Question:** Create a discount table from 5 to 50, increasing by 5.

**Answer:**

```
DiscountTable =
GENERATESERIES(
    5,
    50,
    5
)
```

## **18. ROW()**

**Meaning:** Create a table containing only one row.

**Question:** Create a one-row summary containing Total Sales, Total Quantity and Total Orders.

**DAX Formula:**

```
SalesSummary =
ROW(
    "Total Sales", [Total Sales],
    "Total Quantity", [Total Quantity],
    "Total Orders", [Total Orders]
)
```

**Expected Output:**

| Total Sales | Total Quantity | Total Orders |
| ----------- | -------------- | ------------ |
| 224500      | 23             | 12           |

**Explanation:**

ROW creates one row with multiple columns.

**Practice Question:** Find maximum and minimum sales in a single-row table.

**Answer:**

```
SalesMinMax =
ROW(
    "Maximum Sales", MAX(Sales[SalesAmount]),
    "Minimum Sales", MIN(Sales[SalesAmount])
)
```

## **19. DATATABLE()**

**Meaning:** Create a table manually using DAX.

**Question:** Create an employee table.

**DAX Formula:**

```
Employee =
DATATABLE(
    "EmployeeID", INTEGER,
    "EmployeeName", STRING,
    "Department", STRING,
    "Salary", INTEGER,
    {
        {101, "Amit", "Sales", 30000},
        {102, "Priya", "HR", 35000},
        {103, "Rahul", "IT", 45000},
        {104, "Sneha", "Finance", 40000},
        {105, "Neha", "IT", 50000}
    }
)
```

**Expected Output:**

| EmployeeID | EmployeeName | Department | Salary |
| ---------- | ------------ | ---------- | ------ |
| 101        | Amit         | Sales      | 30000  |
| 102        | Priya        | HR         | 35000  |
| 103        | Rahul        | IT         | 45000  |
| 104        | Sneha        | Finance    | 40000  |
| 105        | Neha         | IT         | 50000  |

**Explanation:**

- Define column names.
- Specify data types.
- Insert values manually.
- Power BI creates a new table.

**Practice Question:** Create a sales target table with three target levels.

**Answer:**

```
SalesTargets =
DATATABLE(
    "TargetLevel", STRING,
    "TargetAmount", INTEGER,
    {
        {"Bronze", 50000},
        {"Silver", 100000},
        {"Gold", 200000}
    }
)
```

# **4. Quick Revision Table**

| No. | Function           | Purpose                        |
| --- | ------------------ | ------------------------------ |
| 1   | RELATED()          | Fetch related value            |
| 2   | RELATEDTABLE()     | Return related records         |
| 3   | LOOKUPVALUE()      | Search matching value          |
| 4   | USERELATIONSHIP()  | Activate inactive relationship |
| 5   | CROSSFILTER()      | Change filter direction        |
| 6   | TREATAS()          | Create virtual relationship    |
| 7   | ADDCOLUMNS()       | Add calculated columns         |
| 8   | SELECTCOLUMNS()    | Select specific columns        |
| 9   | SUMMARIZE()        | Group data                     |
| 10  | SUMMARIZECOLUMNS() | Create summary table           |
| 11  | GROUPBY()          | Group and aggregate records    |
| 12  | TOPN()             | Return top N records           |
| 13  | UNION()            | Combine tables                 |
| 14  | INTERSECT()        | Find common records            |
| 15  | EXCEPT()           | Find unmatched records         |
| 16  | CROSSJOIN()        | Create all combinations        |
| 17  | GENERATESERIES()   | Generate number series         |
| 18  | ROW()              | Create a single-row table      |
| 19  | DATATABLE()        | Create manual table            |

# **5. Student Practice Assignment**

Complete these questions independently using the Sales Dataset.

| No. | Practical Question                               | Function         |
| --- | ------------------------------------------------ | ---------------- |
| 1   | Fetch CustomerName into Sales                    | RELATED          |
| 2   | Fetch ProductName into Sales                     | RELATED          |
| 3   | Count sales transactions per customer            | RELATEDTABLE     |
| 4   | Fetch City without using a relationship          | LOOKUPVALUE      |
| 5   | Calculate sales using DeliveryDate               | USERELATIONSHIP  |
| 6   | Enable bidirectional filtering                   | CROSSFILTER      |
| 7   | Filter Sales using a disconnected Customer table | TREATAS          |
| 8   | Add GST and Net Amount columns                   | ADDCOLUMNS       |
| 9   | Create a table with only ProductName and Price   | SELECTCOLUMNS    |
| 10  | Calculate total sales by customer                | SUMMARIZE        |
| 11  | Calculate sales by product category              | SUMMARIZECOLUMNS |
| 12  | Calculate profit by customer                     | GROUPBY          |
| 13  | Find top 5 customers by sales                    | TOPN             |
| 14  | Combine two sales tables                         | UNION            |
| 15  | Find customers purchasing in both months         | INTERSECT        |
| 16  | Find customers who purchased only in January     | EXCEPT           |
| 17  | Create all product and customer combinations     | CROSSJOIN        |
| 18  | Generate numbers from 1 to 100                   | GENERATESERIES   |
| 19  | Create a single-row sales KPI table              | ROW              |
| 20  | Create an employee table manually                | DATATABLE        |

**Important instruction for students:** Create calculated tables using Modeling → New Table, calculated columns using Modeling → New Column, and measures using Modeling → New Measure. Do not confuse these three options.
