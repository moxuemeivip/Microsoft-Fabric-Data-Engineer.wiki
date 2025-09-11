Understandable diagram(From Power BI):

<img width="848" height="362" alt="image" src="https://github.com/user-attachments/assets/a862aabe-440c-4a9a-8aec-a61243e3260e" /><br>

<img width="531" height="147" alt="image" src="https://github.com/user-attachments/assets/3cb70909-a93a-4c8e-88b3-362eb2fdafd9" /><br>


<img width="627" height="182" alt="image" src="https://github.com/user-attachments/assets/e0210ffb-6a95-4678-8f95-495698823f8b" /><br>

[tables for merging](https://learn.microsoft.com/en-us/power-query/merge-queries-overview#identify-tables-for-merging)


SQL Server Joins:

<img width="614" height="807" alt="image" src="https://github.com/user-attachments/assets/1573bc71-1831-485f-bf16-2ccb771bd90f" /><br>

SQL Syntax:

```SQL
FROM first_table < join_type > second_table [ ON ( join_condition ) ]
```

[Joins (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins?view=sql-server-ver17)

test with two SQL Server database simple Tables(lulutestemployees and lulutestdepartments):

```SQL
CREATE TABLE dbo.lulutestemployees (
    id INT,
    name VARCHAR(50)
);

-- Insert 10 rows into employees
INSERT INTO lulutestemployees (id, name)
VALUES (1, 'Alice'), (2, 'Bob'), (3, 'Charlie'), (4, 'David'), (5, 'Eva'),
       (6, 'Frank'), (7, 'Grace'), (8, 'Helen'), (9, 'Ian'), (10, 'Jane');

```

```SQL
SELECT * FROM lulutestemployees
```
<img width="92" height="218" alt="image" src="https://github.com/user-attachments/assets/2dea6ce3-58d3-4c9e-8f9c-92ebc7ca5415" /><br>

```SQL
-- Right table: departments
CREATE TABLE dbo.lulutestdepartments (
    emp_id INT,
    department_name VARCHAR(50)
);


INSERT INTO lulutestdepartments (emp_id, department_name)
VALUES (1, 'HR'), (1, 'Finance'), (1, 'IT'), (1, 'Marketing'), (1, 'Sales'),
       (1, 'Legal'), (1, 'Admin'), (1, 'Support'), (1, 'R&D'), (1, 'QA'),
	   (2, 'Finance'), (2, 'IT'), (2, 'Marketing'), (2, 'Sales'),
	   (3, 'Legal'), (3, 'Admin'), (3, 'Support'), (3, 'QA'),
	   (4, 'Finance'), (4, 'IT'), (4, 'Marketing'),
	   (5, 'Legal'), (5, 'Admin'), (5, 'Support'),
	   (6, 'IT'), (6, 'Marketing'),
	   (7, 'Admin');
```

```SQL
SELECT * FROM dbo.lulutestdepartments
```
result with 27 rows:

<img width="200" height="542" alt="image" src="https://github.com/user-attachments/assets/2728b89d-8d9b-470c-b668-dda072b95b56" /><br>



INNER JOIN: Returns rows with matching values in both tables

<img width="115" height="108" alt="image" src="https://github.com/user-attachments/assets/c88353d3-1a9f-41dd-baa4-2a46b8e1b5fb" /><br>


```SQL
SELECT e.id, e.name, d.department_name
FROM lulutestemployees e
INNER JOIN lulutestdepartments d on d.emp_id= e.id;
```

<img width="210" height="538" alt="image" src="https://github.com/user-attachments/assets/ccf3ffae-f50b-406f-be4a-874b4a0d4c9b" /><br>


LEFT (OUTER) JOIN: Returns all rows from the left table and matched rows from the right table. Unmatched rows in the right table are filled with NULL

<img width="115" height="114" alt="image" src="https://github.com/user-attachments/assets/cc187d2c-3504-4b72-9dc9-48e625898001" /><br>


```SQL
SELECT e.id, e.name, d.department_name
FROM lulutestemployees e
LEFT OUTER JOIN lulutestdepartments d on d.emp_id= e.id;

-- OR
SELECT e.id, e.name, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutestdepartments d on d.emp_id= e.id;
```

<img width="213" height="617" alt="image" src="https://github.com/user-attachments/assets/0cc5dca9-2e00-4c45-8bc8-e9f6b7d159a4" /><br>


RIGHT (OUTER) JOIN: Returns all rows from the right table and matched rows from the left table.

<img width="117" height="112" alt="image" src="https://github.com/user-attachments/assets/bae3af3f-b403-4c4e-96e7-061e1951c84c" /><br>


```SQL
INSERT INTO lulutestdepartments (emp_id, department_name)
VALUES (11, 'HR'), (12, 'Finance'), (13, 'IT'), (14, 'Marketing'), (14, 'Sales')

SELECT * FROM dbo.lulutestdepartments
```

<img width="196" height="653" alt="image" src="https://github.com/user-attachments/assets/f221b2bb-400d-46b3-8dc8-60bb7592f6cb" /><br>


```SQL
SELECT d.emp_id,d.department_name,e.id, e.name
FROM lulutestemployees e
RIGHT JOIN lulutestdepartments d on d.emp_id= e.id;

--OR
SELECT d.emp_id,d.department_name,e.id, e.name
FROM lulutestemployees e
RIGHT OUTER JOIN lulutestdepartments d on d.emp_id= e.id;
```

<img width="288" height="653" alt="image" src="https://github.com/user-attachments/assets/24103c69-9448-4a00-986a-dfc053733913" /><br>

FULL (OUTER) JOIN: Combines results of both LEFT and RIGHT joins, returning all rows from both tables with NULL for unmatched rows.

<img width="115" height="113" alt="image" src="https://github.com/user-attachments/assets/60718861-0d68-46bd-bd86-9242d1507b5a" /><br>


```SQL
SELECT e.id, e.name,d.emp_id,d.department_name
FROM lulutestemployees e
FULL OUTER JOIN lulutestdepartments d on d.emp_id= e.id;

--OR
SELECT e.id, e.name,d.emp_id,d.department_name
FROM lulutestemployees e
FULL JOIN lulutestdepartments d on d.emp_id= e.id;
```
<img width="290" height="716" alt="image" src="https://github.com/user-attachments/assets/e1dfe7c9-1137-454a-a682-50d237a97863" /><br>

CROSS JOIN: Produces a Cartesian product of two tables


```SQL
SELECT e.id, e.name,d.emp_id,d.department_name
FROM lulutestemployees e
CROSS JOIN lulutestdepartments d;
```
Result with: 10rows x 32rows = 320rows

<img width="336" height="648" alt="image" src="https://github.com/user-attachments/assets/c6940421-9b84-4873-bbe9-e7f096ed8fe2" /><br>
<img width="330" height="611" alt="image" src="https://github.com/user-attachments/assets/d1b3ccad-c8e3-4e87-969f-868f2ac56d48" /><br>
<img width="326" height="643" alt="image" src="https://github.com/user-attachments/assets/618017e4-c627-4876-b0a8-a07b760d2db7" /><br>


***

Question:

Max rows after joining 10 rows x 10 rows(LEFT JOIN)? 100rows

<img width="743" height="220" alt="image" src="https://github.com/user-attachments/assets/e1f8c27e-3240-417c-bd36-a4abcf27148f" /><br>


```SQL
SELECT * FROM lulutestemployees
```
<img width="130" height="233" alt="image" src="https://github.com/user-attachments/assets/21f82c94-0713-4e2e-a668-da6f3c13c52b" /><br>

```SQL
CREATE TABLE dbo.lulutest01departments (
    emp_id INT,
    department_name VARCHAR(50)
);

INSERT INTO lulutest01departments (emp_id, department_name)
VALUES (2, 'HR'), (2, 'Finance'), (2, 'IT'), (2, 'Marketing'), (2, 'Sales'),
       (2, 'Legal'), (2, 'Admin'), (2, 'Support'), (2, 'R&D'), (2, 'QA');

--DELETE FROM lulutest01departments;

SELECT * FROM lulutest01departments
```
<img width="189" height="213" alt="image" src="https://github.com/user-attachments/assets/a52fd0c9-6f48-4762-9540-fe64ed63dc9b" /><br>


```SQL
SELECT e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="273" height="408" alt="image" src="https://github.com/user-attachments/assets/7073858f-661c-48c0-9179-d09ea648d245" /><br>


```SQL
SELECT e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d 
on 1 = 1;
```
<img width="405" height="635" alt="image" src="https://github.com/user-attachments/assets/d4b42725-1c82-49d3-85a9-fbbb2ca3a027" /><br>

```SQL
SELECT d.emp_id, d.department_name,e.id, e.name
FROM lulutestemployees e
RIGHT JOIN lulutest01departments d 
on 1 = 1;
```
<img width="401" height="633" alt="image" src="https://github.com/user-attachments/assets/74d4e32d-9777-4d4d-b9db-fc58cab5d144" /><br>



***
difference between INNER JOIN and LEFT JOIN

The difference between INNER JOIN and LEFT JOIN in SQL lies in how they handle unmatched rows between the two tables being joined.

🔹 INNER JOIN

Returns only the rows that have matching values in both tables.

If there is no match, the row is excluded from the result.

🔹 LEFT JOIN (or LEFT OUTER JOIN)

Returns all rows from the left table, and the matched rows from the right table.

If there is no match, the result is NULL on the right side.

<img width="755" height="272" alt="image" src="https://github.com/user-attachments/assets/3b43e011-11e4-453c-b07f-ba27ec88674b" /><br>


***
what are indexes and when to use them?

In SQL, **indexes** are special data structures that improve the **speed of data retrieval** operations on a database table, at the cost of additional space and slower write operations (like `INSERT`, `UPDATE`, and `DELETE`).

---

### 🔍 What is an Index?

Think of an index like the index in a book — it helps you find information faster without scanning every page. In a database, an index allows the query engine to **quickly locate rows** without scanning the entire table.

---

### 🧱 Types of Indexes

- **Single-column index**: Based on one column.
- **Composite index**: Based on two or more columns.
- **Unique index**: Ensures all values in the indexed column(s) are unique.
- **Full-text index**: Used for searching large text fields.
- **Clustered vs. Non-clustered**:
  - **Clustered**: Sorts and stores the data rows in the table based on the index.
  - **Non-clustered**: Stores a separate structure with pointers to the actual data.

---

### ✅ When to Use Indexes

Use indexes when:
- You frequently use a column in `WHERE`, `JOIN`, `ORDER BY`, or `GROUP BY`.
- You need to enforce **uniqueness** (e.g., email addresses).
- You want to **speed up searches** on large tables.

---

### ⚠️ When *Not* to Use Indexes

Avoid over-indexing when:
- The table is small (indexes won’t help much).
- The column has **low cardinality** (few unique values, like `gender`).
- You do **frequent writes** (indexes slow down `INSERT`, `UPDATE`, `DELETE`).

---

### 📌 Example

```sql
-- Create an index on the 'email' column
CREATE INDEX idx_email ON users(email);
```

This helps speed up queries like:
```sql
SELECT * FROM users WHERE email = 'lulu@example.com';
```

***
Query is very slow, how do you fix it? For example add indexes, partitions, filtering, reduce qty of joins, pre-calculate tables? provide some best practice with user scenarios.


When a SQL query is slow, there are several strategies you can use to improve performance. Here's a breakdown of **best practices** with **realistic user scenarios** to help you decide what to apply and when:

---

## 🚀 1. Add Indexes
**Use when**: Queries frequently filter (`WHERE`), join (`JOIN`), or sort (`ORDER BY`) on specific columns.

**Example**:  
You often run:
```sql
SELECT * FROM orders WHERE customer_id = 123;
```
✅ Add an index:
```sql
CREATE INDEX idx_customer_id ON orders(customer_id);
```

**Tip**: Use **composite indexes** for multi-column filters or joins.

---

## 🧱 2. Use Partitioning
**Use when**: Tables are **very large** (millions+ rows) and queries often filter by a specific range (e.g., date, region).

**Example**:  
You query sales data by month:
```sql
SELECT * FROM sales WHERE sale_date BETWEEN '2025-01-01' AND '2025-01-31';
```
✅ Partition the table by `sale_date` to scan only relevant partitions.

Here’s a simple example of how **partitioning** works in SQL, using a sales table that stores millions of rows across multiple years.

#### 🧱 Scenario: Monthly Sales Data

You have a table:

```sql
CREATE TABLE sales (
    id INT,
    sale_date DATE,
    region VARCHAR(50),
    amount DECIMAL(10, 2)
);
```

You frequently query by `sale_date`, like:

```sql
SELECT SUM(amount)
FROM sales
WHERE sale_date BETWEEN '2025-01-01' AND '2025-01-31';
```

#### ✅ Step 1: Create a Partitioned Table

Partition the table by **month** using `RANGE` partitioning (syntax may vary by database, e.g., PostgreSQL, MySQL, SQL Server):

```sql
CREATE TABLE sales_partitioned (
    id INT,
    sale_date DATE,
    region VARCHAR(50),
    amount DECIMAL(10, 2)
)
PARTITION BY RANGE (sale_date) (
    PARTITION p2025_01 VALUES LESS THAN ('2025-02-01'),
    PARTITION p2025_02 VALUES LESS THAN ('2025-03-01'),
    PARTITION p2025_03 VALUES LESS THAN ('2025-04-01')
    -- Add more partitions as needed
);
```

#### ✅ Step 2: Query the Partitioned Table

Now, when you run:

```sql
SELECT SUM(amount)
FROM sales_partitioned
WHERE sale_date BETWEEN '2025-01-01' AND '2025-01-31';
```

➡️ The database will **only scan the `p2025_01` partition**, not the entire table — greatly improving performance.

#### 🧠 Benefits of Partitioning

- **Faster queries**: Only relevant partitions are scanned.
- **Easier maintenance**: You can drop or archive old partitions.
- **Improved parallelism**: Queries can run on multiple partitions simultaneously.

---

## 🧹 3. Filter Early
**Use when**: You can reduce the number of rows before joins or aggregations.

**Example**:
```sql
-- Bad: joins all rows before filtering
SELECT * FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE c.region = 'Asia';
```
✅ Better:
```sql
-- Filter customers first
SELECT * FROM orders o
JOIN (SELECT * FROM customers WHERE region = 'Asia') c
ON o.customer_id = c.id;
```

---

## 🔗 4. Reduce Number of Joins
**Use when**: You’re joining many tables but only need a few fields.

**Example**:  
Instead of joining 5 tables for a report, consider:
- Pre-aggregating data into a summary table.
- Using views or materialized views.

---

## 🧮 5. Pre-calculate or Cache Results
**Use when**: You run the same expensive aggregations repeatedly.

**Example**:  
You frequently run:
```sql
SELECT customer_id, SUM(amount) FROM transactions GROUP BY customer_id;
```
✅ Create a summary table:
```sql
CREATE TABLE customer_totals AS
SELECT customer_id, SUM(amount) AS total_spent
FROM transactions
GROUP BY customer_id;
```
Then update it periodically.

---

## 🧠 6. Analyze Execution Plan
**Use when**: You want to understand **why** a query is slow.

Use:
```sql
EXPLAIN ANALYZE SELECT ...
```
Look for:
- Full table scans
- Missing indexes
- Costly joins

---

## 🧰 7. Other Tips
- Avoid `SELECT *` — only fetch needed columns.
- Use `LIMIT` for pagination.
- Avoid functions on indexed columns in `WHERE` (e.g., `WHERE YEAR(date) = 2025`).
- Use `WITH` (CTEs) to simplify and optimize complex queries.

---

Would you like to share a specific slow query or schema? I can help analyze and suggest targeted improvements.








