## 13. ADVANCED SQL

Advanced SQL concepts are used to perform complex calculations, analyze data, rank records, and retrieve meaningful insights from large datasets.

---

## 13.1 WINDOW FUNCTIONS

### Definition
**Window Functions** perform calculations across a set of related rows (called a window) without combining them into a single row. Unlike aggregate functions with `GROUP BY`, window functions preserve individual rows in the result.

### Syntax
```sql
SELECT
    column_name,
    WINDOW_FUNCTION() OVER (
        PARTITION BY column_name
        ORDER BY column_name
    ) AS alias_name
FROM table_name;
```

### Important Keywords

| Keyword | Purpose |
|---------|---------|
| `OVER()` | Defines the window of rows used for calculation. |
| `PARTITION BY` | Divides rows into separate groups. |
| `ORDER BY` | Defines the order of rows within each window. |
| `ROWS` | Defines a specific physical range of rows in a window frame. |
| `RANGE` | Defines a logical range of rows based on ordering values. |

### Example
```sql
-- Display each employee's salary and the average salary
SELECT
    name,
    department,
    salary,
    AVG(salary) OVER() AS average_salary
FROM employees;
```

**Output:**

| name | department | salary | average_salary |
|------|------------|--------|----------------|
| Aarav | IT | 60000 | 55833.33 |
| Priya | HR | 45000 | 55833.33 |
| Rohan | IT | 55000 | 55833.33 |
| Sneha | Finance | 70000 | 55833.33 |
| Karan | HR | 40000 | 55833.33 |
| Anjali | IT | 65000 | 55833.33 |

### 1. PARTITION BY

**Definition:** `PARTITION BY` divides rows into separate groups based on a specified column. Calculations are performed independently within each group.

**Example**
```sql
-- Calculate average salary department-wise
SELECT
    name,
    department,
    salary,
    AVG(salary) OVER(
        PARTITION BY department
    ) AS department_avg_salary
FROM employees;
```

**Meaning:** Displays every employee along with the average salary of their department.

### 2. ORDER BY Inside OVER()

**Definition:** `ORDER BY` inside the `OVER()` clause determines the order in which window calculations are performed.

**Example**
```sql
-- Calculate running total of salaries
SELECT
    name,
    salary,
    SUM(salary) OVER(
        ORDER BY emp_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM employees;
```

**Output:**

| name | salary | running_total |
|------|--------|---------------|
| Aarav | 60000 | 60000 |
| Priya | 45000 | 105000 |
| Rohan | 55000 | 160000 |
| Sneha | 70000 | 230000 |
| Karan | 40000 | 270000 |
| Anjali | 65000 | 335000 |

### 3. ROW_NUMBER()

**Definition:** Assigns a unique sequential number to each row within a result set or partition, starting from 1.

**Example**
```sql
SELECT
    name,
    department,
    salary,
    ROW_NUMBER() OVER(
        PARTITION BY department
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

**Meaning:** Assigns a separate row number to employees in each department based on their salary.

### 4. LAG()

**Definition:** Returns a value from a previous row in the result set without using a self-join.

**Syntax**
```sql
LAG(column_name, offset, default_value)
OVER (ORDER BY column_name);
```

**Example**
```sql
-- Display the previous employee's salary
SELECT
    name,
    salary,
    LAG(salary) OVER(
        ORDER BY emp_id
    ) AS previous_salary
FROM employees;
```

**Meaning:** Displays the salary of the previous employee based on employee ID. The first employee has NULL because there is no previous row.

### 5. LEAD()

**Definition:** Returns a value from a following row in the result set without using a self-join.

**Syntax**
```sql
LEAD(column_name, offset, default_value)
OVER (ORDER BY column_name);
```

**Example**
```sql
-- Display the next employee's salary
SELECT
    name,
    salary,
    LEAD(salary) OVER(
        ORDER BY emp_id
    ) AS next_salary
FROM employees;
```

**Meaning:** Displays the salary of the next employee based on employee ID. The last employee has NULL because there is no following row.

### Important Points:-
- Window functions use the `OVER()` clause.
- They perform calculations without reducing the number of rows.
- `PARTITION BY` divides records into groups.
- `ORDER BY` controls the calculation sequence inside a window.
- `LAG()` accesses previous rows.
- `LEAD()` accesses following rows.
- `ROW_NUMBER()` assigns unique sequential numbers.
- Window functions are useful for running totals, moving averages, comparisons, and data analysis.
- In MySQL, window functions are supported from version 8.0 onwards.

---

## 13.2 RANKING FUNCTIONS

### Definition
**Ranking Functions** are window functions used to assign rankings or sequential positions to rows based on specified values.

### Types of Ranking Functions

| Function | Purpose |
|----------|---------|
| `ROW_NUMBER()` | Assigns a unique number to every row. |
| `RANK()` | Assigns the same rank to tied values and skips the next rank. |
| `DENSE_RANK()` | Assigns the same rank to tied values without skipping the next rank. |
| `NTILE()` | Divides rows into a specified number of approximately equal groups. |

### Practice Example

Using the `employees` table:

| name | salary |
|------|--------|
| Aarav | 60000 |
| Priya | 45000 |
| Rohan | 55000 |
| Sneha | 70000 |
| Karan | 40000 |
| Anjali | 65000 |

### 1. ROW_NUMBER()

**Definition:** Assigns a unique sequential number to each row, even when two or more rows have the same value.

**Syntax**
```sql
ROW_NUMBER() OVER(ORDER BY column_name DESC)
```

**Example**
```sql
SELECT
    name,
    salary,
    ROW_NUMBER() OVER(
        ORDER BY salary DESC
    ) AS row_number
FROM employees;
```

**Output:**

| name | salary | row_number |
|------|--------|------------|
| Sneha | 70000 | 1 |
| Anjali | 65000 | 2 |
| Aarav | 60000 | 3 |
| Rohan | 55000 | 4 |
| Priya | 45000 | 5 |
| Karan | 40000 | 6 |

### 2. RANK()

**Definition:** Assigns the same rank to rows having equal values. However, it skips the next rank after a tie.

**Example**
```sql
SELECT
    name,
    salary,
    RANK() OVER(
        ORDER BY salary DESC
    ) AS employee_rank
FROM employees;
```

**Output:** Since all employees currently have different salaries, the ranks are 1 to 6.

**Example with duplicate salaries:**
```sql
SELECT
    name,
    salary,
    RANK() OVER(
        ORDER BY salary DESC
    ) AS employee_rank
FROM employees;
```

If two employees have the same salary, both receive the same rank, and the next rank is skipped.

For example:

| name | salary | rank |
|------|--------|------|
| Sneha | 70000 | 1 |
| Anjali | 65000 | 2 |
| Aarav | 60000 | 3 |
| Rohan | 60000 | 3 |
| Priya | 45000 | 5 |

### 3. DENSE_RANK()

**Definition:** Assigns the same rank to rows having equal values, but does not skip the next rank.

**Example**
```sql
SELECT
    name,
    salary,
    DENSE_RANK() OVER(
        ORDER BY salary DESC
    ) AS dense_rank
FROM employees;
```

**Example with duplicate salaries:**

| name | salary | dense_rank |
|------|--------|------------|
| Sneha | 70000 | 1 |
| Anjali | 65000 | 2 |
| Aarav | 60000 | 3 |
| Rohan | 60000 | 3 |
| Priya | 45000 | 4 |

### Difference Between ROW_NUMBER(), RANK() AND DENSE_RANK()

| ROW_NUMBER() | RANK() | DENSE_RANK() |
|--------------|--------|--------------|
| Gives every row a unique number. | Same rank for ties. | Same rank for ties. |
| Never repeats a number. | Skips the next rank after ties. | Does not skip ranks. |
| Useful for unique row numbering. | Useful for competition-style ranking. | Useful for ranking distinct values. |

### 4. NTILE()

**Definition:** Divides the rows into a specified number of approximately equal groups and assigns a group number to each row.

**Syntax**
```sql
NTILE(number_of_groups)
OVER(ORDER BY column_name);
```

**Example**
```sql
-- Divide employees into 3 salary groups
SELECT
    name,
    salary,
    NTILE(3) OVER(
        ORDER BY salary DESC
    ) AS salary_group
FROM employees;
```

**Meaning:** Divides the six employees into three approximately equal groups based on salary.

### 5. Finding the Second Highest Salary Using DENSE_RANK()

**Example**
```sql
WITH salary_ranking AS (
    SELECT
        name,
        salary,
        DENSE_RANK() OVER(
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT name, salary
FROM salary_ranking
WHERE salary_rank = 2;
```

**Meaning:** Finds the second-highest distinct salary and displays the employee or employees receiving it.

### Important Points:-
- Ranking functions are used with the `OVER()` clause.
- `ROW_NUMBER()` always assigns a unique number to each row.
- `RANK()` leaves gaps after tied ranks.
- `DENSE_RANK()` does not leave gaps after tied ranks.
- `NTILE(n)` divides rows into approximately equal groups.
- Use `ORDER BY salary DESC` to rank salaries from highest to lowest.
- Add a secondary column to `ORDER BY` in `ROW_NUMBER()` when you need deterministic ordering for tied values.
- Ranking functions are commonly used to find the highest, second-highest, and top-N records.
- MySQL 8.0 and later support these ranking functions.

---

## 13.3 ADVANCED QUERY TECHNIQUES

### Definition
Advanced Query Techniques are methods used to solve complex database problems, retrieve specific records, compare values, and perform analytical operations efficiently.

### 1. UNION AND UNION ALL

**Definition:**
- `UNION` combines the results of two or more SELECT queries and removes duplicate rows.
- `UNION ALL` combines results without removing duplicates.

**Syntax**
```sql
SELECT column_name FROM table1
UNION
SELECT column_name FROM table2;
```

**Example**
```sql
-- Combine employee names from two queries
SELECT name FROM employees
WHERE department = 'IT'

UNION

SELECT name FROM employees
WHERE salary > 60000;
```

**Using UNION ALL**
```sql
SELECT name FROM employees
WHERE department = 'IT'

UNION ALL

SELECT name FROM employees
WHERE salary > 60000;
```

### Difference Between UNION and UNION ALL

| UNION | UNION ALL |
|-------|-----------|
| Removes duplicate rows. | Keeps duplicate rows. |
| Performs duplicate elimination. | Does not perform duplicate elimination. |
| Can require additional processing. | Generally faster when duplicates do not need to be removed. |

### 2. EXISTS AND NOT EXISTS

**Definition:**
- `EXISTS` checks whether a subquery returns at least one row.
- `NOT EXISTS` checks whether a subquery returns no rows.

**Syntax**
```sql
SELECT columns
FROM table_name
WHERE EXISTS (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

**Example**
```sql
-- Find employees who have a manager
SELECT e.name
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM employees m
    WHERE m.emp_id = e.manager_id
);
```

**Using NOT EXISTS**
```sql
-- Find employees who do not have a manager
SELECT e.name
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM employees m
    WHERE m.emp_id = e.manager_id
);
```

**Meaning:** `EXISTS` returns employees whose manager ID matches an employee ID. `NOT EXISTS` returns employees without a matching manager record.

### 3. ANY AND ALL

**Definition:**
- `ANY` returns true if a comparison is true for at least one value returned by a subquery.
- `ALL` returns true only if a comparison is true for every value returned by a subquery.

**Syntax**
```sql
SELECT columns
FROM table_name
WHERE column_name > ANY (
    SELECT column_name FROM another_table
);

SELECT columns
FROM table_name
WHERE column_name > ALL (
    SELECT column_name FROM another_table
);
```

**Example**
```sql
-- Find employees earning more than at least one HR employee
SELECT name, salary
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department = 'HR'
);
```

**Using ALL**
```sql
-- Find employees earning more than every HR employee
SELECT name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department = 'HR'
);
```

### 4. Finding Duplicate Records

**Definition:** Duplicate records are rows containing repeated values in one or more specified columns. `GROUP BY` and `HAVING` can be used to identify them.

**Example**
```sql
-- Find departments containing more than one employee
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 1;
```

**Meaning:** Displays departments that appear more than once in the employees table.

### 5. Finding the Nth Highest Salary

**Definition:** This technique is used to retrieve the Nth highest distinct salary from a table.

**Example**
```sql
-- Find the third-highest distinct salary
WITH salary_ranking AS (
    SELECT
        salary,
        DENSE_RANK() OVER(
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT DISTINCT salary
FROM salary_ranking
WHERE salary_rank = 3;
```

**Meaning:** Finds the third-highest distinct salary without counting duplicate salary values as separate ranks.

### 6. Running Total

**Definition:** A Running Total calculates the cumulative sum of values row by row in a specified order.

**Example**
```sql
SELECT
    name,
    salary,
    SUM(salary) OVER(
        ORDER BY emp_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM employees;
```

**Meaning:** Calculates the cumulative salary from the first employee to the current employee based on employee ID.

### 7. Moving Average

**Definition:** A Moving Average calculates the average of values over a specified number of consecutive rows. It is commonly used in financial and business data analysis.

**Example**
```sql
SELECT
    name,
    salary,
    AVG(salary) OVER(
        ORDER BY emp_id
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_average
FROM employees;
```

**Meaning:** Calculates the average salary of the current employee and the two preceding employees. For the first two rows, it averages only the available rows.

### 8. Conditional Aggregation

**Definition:** Conditional Aggregation performs calculations on rows that satisfy specific conditions using aggregate functions with `CASE WHEN`.

**Example**
```sql
-- Count employees department-wise by salary category
SELECT
    department,
    SUM(CASE WHEN salary >= 60000 THEN 1 ELSE 0 END)
        AS high_salary_count,
    SUM(CASE WHEN salary < 60000 THEN 1 ELSE 0 END)
        AS other_salary_count
FROM employees
GROUP BY department;
```

**Meaning:** Counts employees earning 60000 or more and those earning below 60000 in each department.

### Important Points:-
- `UNION` removes duplicate rows, whereas `UNION ALL` keeps them.
- All SELECT statements combined using UNION must return the same number of columns with compatible data types.
- `EXISTS` and `NOT EXISTS` are useful for checking whether related records exist.
- `ANY` compares a value against at least one value returned by a subquery.
- `ALL` compares a value against every value returned by a subquery.
- `GROUP BY` and `HAVING` help identify repeated values.
- `DENSE_RANK()` is useful for finding the Nth highest distinct salary.
- Running totals and moving averages are important analytical techniques.
- Conditional Aggregation combines `CASE WHEN` with aggregate functions.
- Window functions are especially useful in business reporting and data analytics.

---

## PRACTICE QUESTIONS (Solve These!)

### WINDOW FUNCTIONS
1. Display each employee's salary along with the company's average salary using a window function.
2. Calculate the average salary department-wise using `PARTITION BY`.
3. Calculate a running total of employee salaries.
4. Display the previous employee's salary using `LAG()`.
5. Display the next employee's salary using `LEAD()`.
6. Assign row numbers to employees based on salary in descending order.

### RANKING FUNCTIONS
7. Rank all employees based on salary using `RANK()`.
8. Assign dense ranks to employees based on salary using `DENSE_RANK()`.
9. Divide employees into three salary groups using `NTILE()`.
10. Find the second-highest distinct salary using `DENSE_RANK()`.
11. Find the third-highest distinct salary.
12. Rank employees separately within each department.

### ADVANCED QUERY TECHNIQUES
13. Combine employee names from two SELECT queries using `UNION`.
14. Combine results using `UNION ALL`.
15. Find employees who have a manager using `EXISTS`.
16. Find employees who do not have a manager using `NOT EXISTS`.
17. Find employees earning more than at least one HR employee using `ANY`.
18. Find employees earning more than all HR employees using `ALL`.
19. Find departments having more than one employee.
20. Calculate the running total of salaries.
21. Calculate a moving average of salaries using a three-row window.
22. Count high-salary and other-salary employees department-wise using conditional aggregation.

---

*Author: Priya Yadav — Learning, practicing, and improving one query at a time.*
