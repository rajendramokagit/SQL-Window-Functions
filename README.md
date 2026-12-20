# SQL Window Functions

A practical guide to SQL window functions, with syntax, examples, and
common interview scenarios.

## Table of Contents

-   [1. What Are Window Functions?](#1-what-are-window-functions)
-   [2. Basic Syntax](#2-basic-syntax)
-   [3. Sample Dataset](#3-sample-dataset)
-   [4. Ranking Functions](#4-ranking-functions)
-   [5. Aggregate Window Functions](#5-aggregate-window-functions)
-   [6. Value Functions](#6-value-functions)
-   [7. Window Frames](#7-window-frames)
-   [8. Common Real-Time Use Cases](#8-common-real-time-use-cases)
-   [9. Window Functions vs GROUP BY](#9-window-functions-vs-group-by)
-   [10. Execution and Performance
    Tips](#10-execution-and-performance-tips)
-   [11. Practice Questions](#11-practice-questions)
-   [12. Quick Reference](#12-quick-reference)

## 1. What Are Window Functions?

A **window function** performs a calculation across a set of rows
related to the current row. This set of rows is called a *window*.

Unlike `GROUP BY`, a window function does not collapse multiple rows
into one. It returns a calculated value for each row while preserving
the individual rows.

Common uses include:

-   Ranking employees by salary within each department.
-   Finding the previous or next transaction.
-   Calculating running totals and moving averages.
-   Identifying the first or latest record in each group.
-   Comparing current-period values with previous-period values.
-   Finding duplicates and gaps in sequences.

## 2. Basic Syntax

``` sql
function_name(expression) OVER (
    [PARTITION BY column1, column2, ...]
    [ORDER BY column3 [ASC | DESC]]
    [ROWS | RANGE frame_clause]
)
```

  -----------------------------------------------------------------------
  Clause                              Purpose
  ----------------------------------- -----------------------------------
  `function_name()`                   The window function to execute,
                                      such as `ROW_NUMBER()` or `SUM()`.

  `PARTITION BY`                      Divides rows into independent
                                      groups. The function restarts for
                                      each partition.

  `ORDER BY`                          Defines the order of rows inside
                                      each partition.

  `ROWS` / `RANGE`                    Defines which rows are included in
                                      a frame-based calculation.
  -----------------------------------------------------------------------

`PARTITION BY` is optional. If omitted, the entire result set is treated
as one partition.

## 3. Sample Dataset

The examples below use an `employees` table.

``` sql
CREATE TABLE employees (
    employee_id   INT,
    employee_name VARCHAR(50),
    department    VARCHAR(30),
    salary        DECIMAL(10, 2),
    hire_date     DATE
);

INSERT INTO employees
    (employee_id, employee_name, department, salary, hire_date)
VALUES
    (101, 'Amit',  'IT',      90000, '2021-01-10'),
    (102, 'Neha',  'IT',      85000, '2022-03-15'),
    (103, 'Rahul', 'IT',      90000, '2020-07-20'),
    (104, 'Priya', 'HR',      70000, '2021-05-12'),
    (105, 'Kiran', 'HR',      65000, '2023-02-01'),
    (106, 'John',  'Finance', 80000, '2022-08-18'),
    (107, 'Sara',  'Finance', 75000, '2020-11-25');
```

## 4. Ranking Functions

Ranking functions assign a position to each row based on the `ORDER BY`
clause.

### 4.1 ROW_NUMBER()

Assigns a unique sequential number to each row within a partition. Ties
are still assigned different numbers.

``` sql
SELECT
    employee_id,
    employee_name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY salary DESC, employee_id
    ) AS row_num
FROM employees;
```

**Use case:** Select the latest record per customer, remove duplicates,
or return the top N records per group.

### 4.2 RANK()

Assigns the same rank to tied values and leaves gaps in the ranking
sequence.

``` sql
SELECT
    employee_name,
    department,
    salary,
    RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

For values `90000, 90000, 85000`, the ranks are `1, 1, 3`.

### 4.3 DENSE_RANK()

Assigns the same rank to tied values but does not leave gaps.

``` sql
SELECT
    employee_name,
    department,
    salary,
    DENSE_RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS dense_salary_rank
FROM employees;
```

For values `90000, 90000, 85000`, the ranks are `1, 1, 2`.

### 4.4 NTILE(n)

Divides ordered rows into approximately equal-sized buckets.

``` sql
SELECT
    employee_name,
    salary,
    NTILE(4) OVER (ORDER BY salary DESC) AS salary_quartile
FROM employees;
```

**Use case:** Segment customers or employees into quartiles, deciles, or
other groups.

## 5. Aggregate Window Functions

Aggregate functions can be used with `OVER()` to calculate values
without grouping away individual rows.

### 5.1 SUM() --- Running Total

``` sql
SELECT
    employee_id,
    employee_name,
    department,
    salary,
    SUM(salary) OVER (
        PARTITION BY department
        ORDER BY hire_date, employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_salary_total
FROM employees;
```

### 5.2 AVG() --- Department Average

``` sql
SELECT
    employee_name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS department_avg_salary
FROM employees;
```

### 5.3 MIN() and MAX()

``` sql
SELECT
    employee_name,
    department,
    salary,
    MIN(salary) OVER (PARTITION BY department) AS min_salary,
    MAX(salary) OVER (PARTITION BY department) AS max_salary
FROM employees;
```

### 5.4 COUNT()

``` sql
SELECT
    employee_name,
    department,
    COUNT(*) OVER (
        PARTITION BY department
    ) AS employees_in_department
FROM employees;
```

**Use case:** Show each employee alongside department-level statistics,
such as total headcount, average salary, or maximum salary.

## 6. Value Functions

### 6.1 LAG()

Returns a value from a preceding row in the ordered partition.

``` sql
SELECT
    employee_id,
    employee_name,
    salary,
    LAG(salary, 1) OVER (
        ORDER BY hire_date, employee_id
    ) AS previous_employee_salary
FROM employees;
```

Syntax:

``` sql
LAG(expression, offset, default_value) OVER (...)
```

-   `offset` defaults to `1`.
-   `default_value` is returned when the requested preceding row does
    not exist.

**Use case:** Compare current-month sales with previous-month sales or
identify changes between consecutive events.

### 6.2 LEAD()

Returns a value from a following row.

``` sql
SELECT
    employee_id,
    employee_name,
    salary,
    LEAD(salary, 1) OVER (
        ORDER BY hire_date, employee_id
    ) AS next_employee_salary
FROM employees;
```

**Use case:** Compare a transaction with the next transaction or inspect
the next event in a sequence.

### 6.3 FIRST_VALUE()

Returns the first value in the window frame.

``` sql
SELECT
    employee_name,
    department,
    salary,
    FIRST_VALUE(employee_name) OVER (
        PARTITION BY department
        ORDER BY salary DESC, employee_id
    ) AS highest_paid_employee
FROM employees;
```

### 6.4 LAST_VALUE()

Returns the last value in the window frame. Be careful: the default
frame often ends at the current row or its peer group, so `LAST_VALUE()`
may not return the last row in the full partition.

``` sql
SELECT
    employee_name,
    department,
    salary,
    LAST_VALUE(employee_name) OVER (
        PARTITION BY department
        ORDER BY salary, employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS highest_salary_ordered_last_employee
FROM employees;
```

The example orders salary ascending, so the last row has the highest
salary.

## 7. Window Frames

A window frame defines the subset of rows used by a frame-aware window
calculation.

Common frame boundaries:

  Frame boundary          Meaning
  ----------------------- -----------------------------------------------------
  `UNBOUNDED PRECEDING`   First row in the partition
  `n PRECEDING`           n rows before the current row
  `CURRENT ROW`           Current row (and, with `RANGE`, possibly its peers)
  `n FOLLOWING`           n rows after the current row
  `UNBOUNDED FOLLOWING`   Last row in the partition

### 7.1 Running Total

``` sql
SUM(amount) OVER (
    PARTITION BY customer_id
    ORDER BY transaction_date, transaction_id
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
)
```

### 7.2 Moving Average of the Current and Previous Two Rows

``` sql
AVG(amount) OVER (
    PARTITION BY customer_id
    ORDER BY transaction_date, transaction_id
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

### ROWS vs RANGE

-   `ROWS` uses physical row positions in the ordered partition.
-   `RANGE` uses the ordering value and includes peer rows with matching
    ordering values according to the frame definition.

For predictable row-by-row calculations, use `ROWS` and provide a
deterministic ordering (for example, add a unique transaction ID as a
tie-breaker).

## 8. Common Real-Time Use Cases

### 8.1 Get the Latest Record for Each Customer

Assume a `customer_orders` table with `customer_id`, `order_id`, and
`order_date`.

``` sql
WITH ranked_orders AS (
    SELECT
        customer_id,
        order_id,
        order_date,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date DESC, order_id DESC
        ) AS rn
    FROM customer_orders
)
SELECT customer_id, order_id, order_date
FROM ranked_orders
WHERE rn = 1;
```

### 8.2 Find the Top 3 Salaries in Each Department

``` sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        employee_name,
        department,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE salary_rank <= 3;
```

Use `DENSE_RANK()` when you want the top three distinct salary levels.
Use `ROW_NUMBER()` when you need at most three rows per department.

### 8.3 Identify Duplicate Records

Assume duplicate business records are defined by the same `email`.

``` sql
WITH duplicates AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY created_at DESC, customer_id DESC
        ) AS rn
    FROM customers
)
SELECT *
FROM duplicates
WHERE rn > 1;
```

This identifies older rows after choosing the newest row as the
survivor. Review the results before deleting anything.

### 8.4 Compare Current and Previous Month Sales

Assume a `monthly_sales` table with one row per month and product.

``` sql
SELECT
    product_id,
    sales_month,
    sales_amount,
    LAG(sales_amount) OVER (
        PARTITION BY product_id
        ORDER BY sales_month
    ) AS previous_month_sales,
    sales_amount
      - LAG(sales_amount) OVER (
            PARTITION BY product_id
            ORDER BY sales_month
        ) AS sales_difference
FROM monthly_sales;
```

This compares each available row with the previous available month. If
months can be missing, build a complete calendar-month series first when
the business requirement is to compare strictly consecutive calendar
months.

### 8.5 Calculate Month-over-Month Growth Percentage

``` sql
WITH sales_comparison AS (
    SELECT
        product_id,
        sales_month,
        sales_amount,
        LAG(sales_amount) OVER (
            PARTITION BY product_id
            ORDER BY sales_month
        ) AS previous_month_sales
    FROM monthly_sales
)
SELECT
    product_id,
    sales_month,
    sales_amount,
    previous_month_sales,
    100.0 * (sales_amount - previous_month_sales)
        / NULLIF(previous_month_sales, 0) AS mom_growth_pct
FROM sales_comparison;
```

`NULLIF()` avoids division by zero. The first month has no previous
value, so its growth is `NULL`.

### 8.6 Find Employees Earning More Than Their Department Average

``` sql
WITH employee_stats AS (
    SELECT
        employee_id,
        employee_name,
        department,
        salary,
        AVG(salary) OVER (
            PARTITION BY department
        ) AS department_avg_salary
    FROM employees
)
SELECT *
FROM employee_stats
WHERE salary > department_avg_salary;
```

### 8.7 Find Gaps Between Events

Assume an `events` table with `entity_id`, `event_id`, and `event_time`.

``` sql
WITH event_sequence AS (
    SELECT
        entity_id,
        event_id,
        event_time,
        LAG(event_time) OVER (
            PARTITION BY entity_id
            ORDER BY event_time, event_id
        ) AS previous_event_time
    FROM events
)
SELECT
    entity_id,
    event_id,
    previous_event_time,
    event_time
FROM event_sequence
WHERE previous_event_time IS NOT NULL;
```

You can extend this query with your database's date-difference function
to calculate the time gap.

## 9. Window Functions vs GROUP BY

  -----------------------------------------------------------------------
  Feature                 Window function         `GROUP BY`
  ----------------------- ----------------------- -----------------------
  Row-level details       Preserves individual    Collapses rows into
                          rows                    groups

  Aggregation             Can calculate group     Calculates one result
                          values per row          per group

  Ranking                 Supports ranking        Does not directly rank
                          functions               rows

  Previous/next row       Supports `LAG()` and    Does not directly
                          `LEAD()`                provide row navigation

  Typical use             Analytics while         Summary reports
                          retaining detail        
  -----------------------------------------------------------------------

Example using `GROUP BY`:

``` sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

Example using a window function:

``` sql
SELECT
    employee_name,
    department,
    salary,
    AVG(salary) OVER (PARTITION BY department) AS avg_salary
FROM employees;
```

The first query returns one row per department. The second returns one
row per employee.

## 10. Execution and Performance Tips

1.  **Filter early when logically valid.** Reduce unnecessary input rows
    before applying window functions.
2.  **Use appropriate partition keys.** A partition should reflect the
    business grouping required by the calculation.
3.  **Avoid unnecessary sorts.** Window `ORDER BY` operations can be
    expensive on large datasets.
4.  **Use deterministic ordering.** Add a unique tie-breaker when rows
    can have equal ordering values.
5.  **Avoid excessive window definitions.** Reuse compatible partition
    and ordering specifications where possible.
6.  **Watch for skew.** A very large partition can become a performance
    bottleneck in distributed systems such as Spark.
7.  **Inspect the execution plan.** Check sorts, shuffles, scans, and
    data movement using the database's query-plan tools.
8.  **Do not use `DISTINCT` as a substitute for correct ranking logic.**
    Define the business key and survivor rule explicitly.

## 11. Quick Reference

  Function            Description
  ------------------- --------------------------------------
  `ROW_NUMBER()`      Unique sequential row number
  `RANK()`            Ranking with gaps after ties
  `DENSE_RANK()`      Ranking without gaps after ties
  `NTILE(n)`          Divides rows into n buckets
  `SUM()`             Sum over a window
  `AVG()`             Average over a window
  `MIN()` / `MAX()`   Minimum / maximum over a window
  `COUNT()`           Count over a window
  `LAG()`             Reads a preceding row's value
  `LEAD()`            Reads a following row's value
  `FIRST_VALUE()`     Returns the first value in the frame
  `LAST_VALUE()`      Returns the last value in the frame

  
