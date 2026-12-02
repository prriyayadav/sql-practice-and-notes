## 11. AGGREGATE FUNCTIONS

### Definition
**Aggregate Functions** are SQL functions used to perform calculations on a group of rows and return a **single value** as a result. They are commonly used with `GROUP BY` and `HAVING`.

### Types of Aggregate Functions

| Function | Purpose |
|----------|---------|
| `COUNT()` | Counts the number of rows |
| `SUM()` | Calculates the total sum |
| `AVG()` | Calculates the average |
| `MIN()` | Returns the smallest value |
| `MAX()` | Returns the largest value |

---

### 1. COUNT()

**Definition:** Counts the total number of rows or non-NULL values in a specified column.

**Syntax**
```sql
SELECT COUNT(column_name) FROM table_name;

-- Count all rows
SELECT COUNT(*) FROM table_name;
```

**Example**
```sql
-- Count all employees
SELECT COUNT(*) AS total_employees
FROM employees;

-- Count employees whose department is IT
SELECT COUNT(*) AS it_employees
FROM employees
WHERE department = 'IT';

-- Count employees with a manager
SELECT COUNT(manager_id) AS employees_with_manager
FROM employees;
```

**Output of the first query:** `6`

### 2. SUM()

**Definition:** Calculates the total sum of values in a numeric column.

**Syntax**
```sql
SELECT SUM(column_name) FROM table_name;
```

**Example**
```sql
-- Calculate total salary of all employees
SELECT SUM(salary) AS total_salary
FROM employees;

-- Calculate total salary of IT employees
SELECT SUM(salary) AS it_total_salary
FROM employees
WHERE department = 'IT';
```

**Output of the first query:** `335000`

### 3. AVG()

**Definition:** Calculates the average value of a numeric column by dividing the sum of values by the number of non-NULL values.

**Syntax**
```sql
SELECT AVG(column_name) FROM table_name;
```

**Example**
```sql
-- Calculate average salary
SELECT AVG(salary) AS average_salary
FROM employees;

-- Calculate average salary in HR
SELECT AVG(salary) AS hr_average_salary
FROM employees
WHERE department = 'HR';
```

**Output of the first query:** `55833.33` (approximately)

### 4. MIN() AND MAX()

**Definition**
- **`MIN()`** returns the smallest value in a column.
- **`MAX()`** returns the largest value in a column.

**Syntax**
```sql
SELECT MIN(column_name) FROM table_name;
SELECT MAX(column_name) FROM table_name;
```

**Example**
```sql
-- Find the lowest salary
SELECT MIN(salary) AS lowest_salary
FROM employees;

-- Find the highest salary
SELECT MAX(salary) AS highest_salary
FROM employees;

-- Find both lowest and highest salaries
SELECT
    MIN(salary) AS lowest_salary,
    MAX(salary) AS highest_salary
FROM employees;
```

**Output:**
- Lowest salary: `40000`
- Highest salary: `70000`

---

### 5. GROUP BY

**Definition:** The `GROUP BY` clause groups rows having the same values in one or more columns. It is commonly used with aggregate functions to perform calculations on each group.

**Syntax**
```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name;
```

**Example**
```sql
-- Count employees in each department
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department;

-- Calculate average salary in each department
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;

-- Calculate total salary in each department
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department;

-- Count employees in each city
SELECT city, COUNT(*) AS total_employees
FROM employees
GROUP BY city;
```

**Output of the first query:**

| department | total_employees |
|------------|-----------------|
| IT | 3 |
| HR | 2 |
| Finance | 1 |

### 6. HAVING

**Definition:** The `HAVING` clause is used to filter groups created by the `GROUP BY` clause based on a specified condition. It is commonly used with aggregate functions.

**Syntax**
```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Example**
```sql
-- Display departments having more than 1 employee
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 1;

-- Display departments with average salary greater than 50000
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;

-- Display departments with total salary above 100000
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 100000;
```

**Output of the first query:**

| department | total_employees |
|------------|-----------------|
| IT | 3 |
| HR | 2 |

---

### Difference Between WHERE and HAVING

| WHERE | HAVING |
|-------|--------|
| Filters individual rows. | Filters grouped results. |
| Applied before grouping. | Applied after grouping. |
| Generally used with normal column conditions. | Commonly used with aggregate functions. |
| Cannot directly use aggregate functions in its condition. | Can use aggregate functions in its condition. |

**Example**
```sql
-- WHERE filters rows before grouping
SELECT department, COUNT(*) AS total_employees
FROM employees
WHERE salary > 45000
GROUP BY department;

-- HAVING filters groups after grouping
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 1;
```

### Important Points:-

- Aggregate functions generally ignore `NULL` values, except `COUNT(*)`, which counts all rows.
- `COUNT(*)` counts all rows, whereas `COUNT(column_name)` counts only non-NULL values.
- `SUM()` and `AVG()` work with numeric columns.
- `MIN()` and `MAX()` can also work with text and date columns.
- `GROUP BY` is used to create groups based on common column values.
- Every selected column that is not inside an aggregate function should generally appear in the `GROUP BY` clause (subject to database-specific functional dependency rules).
- `WHERE` filters rows, whereas `HAVING` filters groups.
- You can use both `WHERE` and `HAVING` in the same query.
- **Order of execution:** `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`.
- Aggregate functions can also be used without `GROUP BY` to calculate a result for the entire table.

---

## PRACTICE QUESTIONS (Solve These!)

1. Count the total number of employees in the `employees` table.
2. Find the total salary paid to all employees.
3. Calculate the average salary of all employees.
4. Find the highest and lowest salary in the company.
5. Count the number of employees in each department.
6. Calculate the average salary of each department.
7. Find the total salary paid in each department.
8. Count the number of employees working in each city.
9. Display departments having more than 1 employee.
10. Display departments whose average salary is greater than 50000.
11. Find departments where the total salary is greater than 100000.
12. Count employees earning more than 50000 in each department, displaying only departments with at least 2 such employees.
13. Find the department with the highest average salary.
14. Display the number of employees who have a manager.
15. Find the highest salary in each department and sort the results in descending order.

---

*Author: Priya Yadav — Learning, practicing, and improving one query at a time.*
