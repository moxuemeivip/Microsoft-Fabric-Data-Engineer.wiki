what happens if you sum 1 and NULL?

<img width="780" height="570" alt="image" src="https://github.com/user-attachments/assets/468da5ed-da59-4a3b-a98a-07322eef00bd" />

Hands on testing from Fabric Notebook and SQL Server database:
<img width="1046" height="246" alt="image" src="https://github.com/user-attachments/assets/08d7b074-6864-4415-8820-b0386d57e94a" />

<img width="285" height="146" alt="image" src="https://github.com/user-attachments/assets/29e95697-eeb6-4915-9bbf-6df3dc041efe" />


***
what window functions do you know? for example: ROW_NUMBER, RANK, DENSE_RANK, SUM() OVER, LAG,LEAD

## ✅ **What is the Concept of Window Functions?**
- **Definition:**  
  A **window function** performs a calculation across a set of rows that are related to the current row, **without collapsing the result into a single row** (unlike `GROUP BY`).
- **Key Feature:**  
  Uses the `OVER()` clause to define a **window (or frame)** of rows for the calculation.
- **Why Useful:**  
  Allows you to compute running totals, rankings, moving averages, and comparisons **while keeping all rows visible**.

**Example:**
```sql
SELECT Employee, Salary,
       SUM(Salary) OVER (PARTITION BY Department ORDER BY HireDate) AS RunningTotal
FROM Employees;
```
This calculates a running total of salaries **per department** without grouping rows.

---

## ✅ **How Window Functions Differ from Other Types**
### **1. Aggregate Functions (with GROUP BY)**
- **Behavior:** Collapse multiple rows into one per group.
- **Example:**
```sql
SELECT Department, SUM(Salary)
FROM Employees
GROUP BY Department;
```
Result: One row per department.

---

### **2. Scalar Functions**
- Operate on a single value and return a single value.
- **Example:** `UPPER(Name)`, `ROUND(Salary, 2)`

---

### **3. Row Functions**
- Return information about the current row only.
- **Example:** `CURRENT_DATE`, `ROWID`

---

### **4. Analytic (Window) Functions**
- Operate on a set of rows **related to the current row**.
- **Example:** `ROW_NUMBER() OVER (ORDER BY Salary DESC)`

---

### ✅ **Key Difference**
- **Aggregate Functions:** Reduce rows → summary result.
- **Window Functions:** Keep all rows → add extra calculated columns.


Does all ROW_NUMBER, RANK, DENSE_RANK, SUM() OVER, LAG,LEAD window functions?

All the functions you listed—**`ROW_NUMBER`**, **`RANK`**, **`DENSE_RANK`**, **`SUM() OVER`**, **`LAG`**, and **`LEAD`**—are **window functions** because they use the `OVER()` clause to operate on a set of rows related to the current row **without collapsing the result set**.

---

### ✅ Why are they considered window functions?
- They calculate values **over a window (or frame)** of rows defined by `OVER()`.
- The window can be defined by:
  - **PARTITION BY** (to group rows logically)
  - **ORDER BY** (to define sequence)
  - **Frame clauses** (e.g., `ROWS BETWEEN ...`)

---

### ✅ Categories of Window Functions:
1. **Ranking Functions**  
   - `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE()`
2. **Aggregate Functions with OVER()**  
   - `SUM() OVER()`, `AVG() OVER()`, `COUNT() OVER()`, etc.
3. **Value Functions**  
   - `LAG()`, `LEAD()`, `FIRST_VALUE()`, `LAST_VALUE()`

---

### ✅ What are other types of functions (NOT window functions)?
- **Aggregate Functions (without OVER)**: `SUM()`, `AVG()`, `COUNT()` with `GROUP BY` → collapse rows.
- **Scalar Functions**: `UPPER()`, `ROUND()`, `LEN()` → operate on single values.
- **Row Functions**: `CURRENT_DATE`, `ROWID` → return info about the current row.

---

<img width="872" height="354" alt="image" src="https://github.com/user-attachments/assets/4c826c34-f0b6-4c7b-b2a0-50bd09ceaa6f" />


**ROW_NUMBER**

[ROW_NUMBER (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/row-number-transact-sql?view=sql-server-ver17)

```SQL
ROW_NUMBER ( )   
    OVER ( [ PARTITION BY value_expression , ... [ n ] ] order_by_clause )
```

```SQL
SELECT 
e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="276" height="414" alt="image" src="https://github.com/user-attachments/assets/62ba8ff0-ea37-4873-8119-6a310c49ce0d" />


```SQL
SELECT 
ROW_NUMBER() OVER(ORDER BY name ASC) AS Row#,
e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```

<img width="323" height="412" alt="image" src="https://github.com/user-attachments/assets/60a9b565-2d37-4ced-aa6f-cece543bad30" />


```SQL
DELETE FROM lulutest01departments;

INSERT INTO lulutest01departments (emp_id, department_name)
VALUES (1, 'HR'), (1, 'Finance'), (1, 'IT'), (1, 'Marketing'), (1, 'Sales'),
       (2, 'Legal'), (2, 'Admin'), (2, 'Support'), (2, 'R&D'), (2, 'QA'),
	   (3, 'Legal'), (3, 'Admin');

SELECT * FROM lulutest01departments
```
<img width="191" height="273" alt="image" src="https://github.com/user-attachments/assets/5218222f-40c8-40ab-8cd6-85487f138df7" />

```SQL
SELECT 
ROW_NUMBER() OVER(ORDER BY name ASC) AS Row#,
e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="322" height="415" alt="image" src="https://github.com/user-attachments/assets/db22355b-3013-48a3-9c99-3cfcd4db3694" />


```SQL
SELECT 
ROW_NUMBER() OVER(PARTITION BY id ORDER BY name ASC) AS Row#,
e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="316" height="411" alt="image" src="https://github.com/user-attachments/assets/f0d97340-6fab-44b2-aed3-f01b3f299cd0" />

**RANK**

[RANK (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/rank-transact-sql?view=sql-server-ver17)

```SQL
SELECT 
RANK() OVER(ORDER BY name ASC) AS Row#,
e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="318" height="407" alt="image" src="https://github.com/user-attachments/assets/26686720-a521-4df1-96a9-493ffe295140" />

```SQL
SELECT 
RANK() OVER(PARTITION BY id ORDER BY name ASC) AS Row#,
e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="316" height="413" alt="image" src="https://github.com/user-attachments/assets/42fa1378-6583-4ce5-9d84-a367c3c29b9a" />


```SQL
SELECT 
RANK() OVER(PARTITION BY id ORDER BY department_name ASC) AS Row#,
e.id,d.department_name, e.name,d.emp_id
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="321" height="407" alt="image" src="https://github.com/user-attachments/assets/bd989615-e7f0-4b39-8d70-ea743636fc13" />

**DENSE_RANK**

[DENSE_RANK (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/dense-rank-transact-sql?view=sql-server-ver17)

comparing RANK() and DENSE_RANK()

✅ Key Difference

RANK(): Assigns ranks with gaps when there are ties.

DENSE_RANK(): Assigns ranks without gaps when there are ties.

```SQL
SELECT 
RANK() OVER( ORDER BY id ASC) AS Row#,
e.id,d.department_name, e.name,d.emp_id
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="320" height="406" alt="image" src="https://github.com/user-attachments/assets/230e4b90-b035-4e88-bf96-fab8b268381a" />


```SQL
SELECT 
DENSE_RANK() OVER( ORDER BY id ASC) AS Row#,
e.id,d.department_name, e.name,d.emp_id
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```

```SQL
SELECT 
DENSE_RANK() OVER( ORDER BY id ASC) AS Row#,
e.id,d.department_name, e.name,d.emp_id
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="313" height="408" alt="image" src="https://github.com/user-attachments/assets/49c8130b-357a-416d-8a65-1dd7d05d478e" />

***


SUM() OVER


```SQL
-- Safety: drop if it already exists
IF OBJECT_ID(N'dbo.lulutestEmployees', N'U') IS NOT NULL
    DROP TABLE dbo.lulutestEmployees;
GO

CREATE TABLE dbo.lulutestEmployees
(
    EmployeeID      INT IDENTITY(1,1) NOT NULL
        CONSTRAINT PK_Employees PRIMARY KEY,
    FirstName       NVARCHAR(50)  NOT NULL,
    LastName        NVARCHAR(50)  NOT NULL,
    Email           NVARCHAR(100) NOT NULL
        CONSTRAINT UQ_Employees_Email UNIQUE,
    Department      NVARCHAR(50)  NOT NULL,      -- e.g., HR, IT, Sales, Finance
    JobTitle        NVARCHAR(100) NOT NULL,
    Salary          DECIMAL(12,2) NOT NULL
        CONSTRAINT CK_Employees_Salary_NonNegative CHECK (Salary >= 0),
    HireDate        DATE          NOT NULL
        CONSTRAINT CK_Employees_HireDate_NotFuture CHECK (HireDate <= CONVERT(date, GETDATE())),
    Score           INT           NULL
        CONSTRAINT CK_Employees_Score_Range CHECK (Score BETWEEN 0 AND 100),
    Region          NVARCHAR(50)  NULL,
    ManagerID       INT           NULL
        CONSTRAINT FK_Employees_Manager
            REFERENCES dbo.lulutestEmployees(EmployeeID),
    -- Convenience computed column
    FullName        AS (FirstName + N' ' + LastName)
);
GO

-- Helpful nonclustered index for common queries
CREATE INDEX IX_Employees_Department_HireDate
    ON dbo.lulutestEmployees(Department, HireDate);



INSERT INTO dbo.lulutestEmployees
    (FirstName, LastName, Email, Department, JobTitle, Salary, HireDate, Score, Region, ManagerID)
VALUES
    (N'Alice', N'Johnson', N'alice.johnson@example.com', N'HR',      N'HR Specialist',               50000.00, '2019-03-15', 95, N'East',  NULL),
    (N'Bob',   N'Smith',   N'bob.smith@example.com',     N'HR',      N'HR Generalist',               60000.00, '2018-07-22', 90, N'East',  NULL),
    (N'Carol', N'Lee',     N'carol.lee@example.com',     N'HR',      N'Recruiter',                   40000.00, '2020-01-10', 90, N'East',  NULL),
    (N'Dave',  N'Kim',     N'dave.kim@example.com',      N'IT',      N'Software Engineer',          100000.00, '2017-05-01', 85, N'North', NULL),
    (N'Emma',  N'Davis',   N'emma.davis@example.com',    N'IT',      N'Senior Software Engineer',   120000.00, '2016-11-30', 88, N'North', NULL),
    (N'Frank', N'Martin',  N'frank.martin@example.com',  N'Sales',   N'Account Executive',           75000.00, '2021-02-18', 92, N'West',  NULL),
    (N'Grace', N'Nguyen',  N'grace.nguyen@example.com',  N'Sales',   N'Account Executive',           73000.00, '2019-08-09', 92, N'West',  NULL),
    (N'Henry', N'Zhao',    N'henry.zhao@example.com',    N'Sales',   N'Sales Manager',               95000.00, '2015-04-03', 89, N'West',  NULL),
    (N'Irene', N'Chen',    N'irene.chen@example.com',    N'Finance', N'Financial Analyst',           68000.00, '2020-06-25', 87, N'South', NULL),
    (N'Jack',  N'Wilson',  N'jack.wilson@example.com',   N'Finance', N'Senior Financial Analyst',     82000.00, '2018-12-12', 90, N'South', NULL),
    (N'Karen', N'Patel',   N'karen.patel@example.com',   N'IT',      N'Data Engineer',                98000.00, '2022-03-05', 91, N'North', NULL),
    (N'Leo',   N'Garcia',  N'leo.garcia@example.com',    N'HR',      N'HR Assistant',                 38000.00, '2023-09-01', 84, N'East',  NULL);

SELECT * FROM lulutestEmployees
```
<img width="990" height="278" alt="image" src="https://github.com/user-attachments/assets/fbdb581f-58bb-4627-9c02-6da84628dd7e" />


```SQL
-- Regular SUM(): collapses to one row per department
SELECT Department, SUM(Salary) AS DeptTotal
FROM dbo.lulutestEmployees
GROUP BY Department;
```
<img width="181" height="124" alt="image" src="https://github.com/user-attachments/assets/2b597461-5a90-4be2-bfa0-1c8e0548473e" />


```SQL
-- SUM() OVER(): keeps each row and adds department total as a column
SELECT
    EmployeeID, FullName, Department, Salary,
    SUM(Salary) OVER (PARTITION BY Department) AS DeptTotal
FROM dbo.lulutestEmployees
ORDER BY Department, Salary DESC;
```
<img width="411" height="276" alt="image" src="https://github.com/user-attachments/assets/c1c711a9-b0a7-4f95-b58b-034f57a65e8b" />

<img width="1514" height="544" alt="image" src="https://github.com/user-attachments/assets/5ff556c2-0fa7-4a25-bb61-c8131048d7f3" />

```SQL
SELECT
    EmployeeID,
    FullName,
    HireDate,
    Salary,
    SUM(Salary) OVER (ORDER BY HireDate
                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotalSalary
FROM dbo.lulutestEmployees
ORDER BY HireDate;
```
<img width="442" height="279" alt="image" src="https://github.com/user-attachments/assets/11b14624-5fd9-4050-9f16-22ea29d6c388" />


```SQL
SELECT
    EmployeeID,
    FullName,
    Score,
    RANK()       OVER (ORDER BY Score DESC) AS ScoreRank#,
    DENSE_RANK() OVER (ORDER BY Score DESC) AS ScoreDenseRank#
FROM dbo.lulutestEmployees
ORDER BY Score DESC, FullName;
```
<img width="440" height="276" alt="image" src="https://github.com/user-attachments/assets/2003c9c1-1e20-4a99-9325-ec0606331968" />


***

In SQL Server, LAG and LEAD are window functions that allow access to data from previous or subsequent rows within the same result set, without requiring self-joins. Both functions are used within an OVER clause, which defines the window or set of rows over which the function operates, and both require an ORDER BY clause within the OVER clause to specify the order of rows for determining the "previous" or "next" row. 
LAG Function: 

• The LAG function retrieves data from a previous row at a specified offset relative to the current row. 
• It is used to look "backward" in the ordered set of rows. 

    LAG(expression [, offset [, default_value]]) OVER (ORDER BY sort_expression [ASC | DESC], ...)

• expression: The column or expression from which to retrieve the value. [[3](https://learnsql.com/blog/lead-and-lag-functions-in-sql/)]  
• offset: (Optional) The number of rows to look backward. Defaults to 1 if not specified. 
• default_value: (Optional) The value to return if the offset goes beyond the beginning of the partition or if the previous row's value is NULL. 

LEAD Function: 

• The LEAD function retrieves data from a subsequent row at a specified offset relative to the current row. 
• It is used to look "forward" in the ordered set of rows. 
• Syntax: 

    LEAD(expression [, offset [, default_value]]) OVER (ORDER BY sort_expression [ASC | DESC], ...)

• The parameters for LEAD are identical in purpose to those of LAG, but they operate in the forward direction. 


***

LAG

Compare Salary to the Previous Hire in the Same Department (LAG)

Scenario: See how each new hire’s salary compares to the previous person hired in the same department. Great for spotting pay progression or compression.

```SQL
WITH Emp AS (
    SELECT
        EmployeeID,
        FullName,
        Department,
        HireDate,
        Salary,
        LAG(Salary, 1, NULL) OVER (
            PARTITION BY Department
            ORDER BY HireDate, EmployeeID
        ) AS PrevDeptSalary
    FROM dbo.lulutestEmployees
)
SELECT
    Department,
    FullName,
    HireDate,
    Salary,
    PrevDeptSalary,
    Salary - PrevDeptSalary          AS DeltaFromPrev,
    CASE
        WHEN PrevDeptSalary IS NULL OR PrevDeptSalary = 0 THEN NULL
        ELSE CAST(100.0*(Salary - PrevDeptSalary)/PrevDeptSalary AS DECIMAL(6,2))
    END                               AS PctChangeFromPrev
FROM Emp
ORDER BY Department, HireDate, FullName;
```
<img width="632" height="281" alt="image" src="https://github.com/user-attachments/assets/a443d13a-7711-482f-b558-6e95b2e62959" />


Company-Wide Days Since Previous Hire (LAG)

Scenario: See the time elapsed between consecutive hires across the entire company

```SQL
SELECT
    FullName,
    HireDate,
    LAG(HireDate) OVER (ORDER BY HireDate, EmployeeID) AS PrevHireDate,
    DATEDIFF(
        DAY,
        LAG(HireDate) OVER (ORDER BY HireDate, EmployeeID),
        HireDate
    ) AS DaysSincePrevHire
FROM dbo.lulutestEmployees
ORDER BY HireDate, EmployeeID;
```
<img width="385" height="272" alt="image" src="https://github.com/user-attachments/assets/f4ed6362-a189-4c76-83fe-558a1651fc94" />


Days Until the Next Hire in the Same Department (LEAD)

Scenario: Find the gap in days between hires within each department to understand hiring cadence.


```SQL
SELECT
    Department,
    FullName,
    HireDate,
    LEAD(HireDate) OVER (
        PARTITION BY Department
        ORDER BY HireDate, EmployeeID
    ) AS NextHireDate,
    DATEDIFF(
        DAY,
        HireDate,
        LEAD(HireDate) OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID)
    ) AS DaysUntilNextHire
FROM dbo.lulutestEmployees
ORDER BY Department, HireDate, EmployeeID;
```
<img width="453" height="274" alt="image" src="https://github.com/user-attachments/assets/bfc0bb6f-9f54-448d-8b3c-62eece32af26" />


Detect Pay Compression (Later Hire Paid Less Than Previous in Dept)

Scenario: Identify employees hired later who are paid less than the person hired just before them in the same department.

```SQL
WITH X AS (
    SELECT
        Department,
        EmployeeID,
        FullName,
        HireDate,
        Salary,
        LAG(FullName) OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID) AS PrevEmp,
        LAG(Salary)   OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID) AS PrevSalary
    FROM dbo.lulutestEmployees
)
SELECT
    Department,
    PrevEmp       AS PreviousEmployee,
    PrevSalary    AS PreviousSalary,
    FullName      AS CurrentEmployee,
    HireDate      AS CurrentHireDate,
    Salary        AS CurrentSalary,
    (Salary - PrevSalary) AS CompressionAmount
FROM X
WHERE PrevSalary IS NOT NULL
  AND Salary < PrevSalary
ORDER BY Department, HireDate;
```
<img width="678" height="186" alt="image" src="https://github.com/user-attachments/assets/31ad152b-d53a-40a3-b610-8bd5c8ac8c94" />

Centered 3-Employee Moving Average of Salary (LAG + LEAD)

Scenario: Smooth out salary line by showing a centered moving average by hire order within a department (uses previous + current + next).

```SQL
WITH S AS (
    SELECT
        Department,
        EmployeeID,
        FullName,
        HireDate,
        Salary,
        LAG(Salary)  OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID) AS prev_sal,
        LEAD(Salary) OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID) AS next_sal
    FROM dbo.lulutestEmployees
)
SELECT
    Department,
    FullName,
    HireDate,
    Salary,
    CAST( (prev_sal + Salary + next_sal) / 3.0 AS DECIMAL(12,2) ) AS Centered3HireAvgSalary
FROM S
WHERE prev_sal IS NOT NULL AND next_sal IS NOT NULL   -- keep only rows with both neighbors
ORDER BY Department, HireDate, FullName;
```
<img width="471" height="126" alt="image" src="https://github.com/user-attachments/assets/2f92f62c-c97f-4850-adaf-a608037cba0e" />

```SQL
    SELECT
        Department,
        EmployeeID,
        FullName,
        HireDate,
        Salary,
        LAG(Salary)  OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID) AS prev_sal,
        LEAD(Salary) OVER (PARTITION BY Department ORDER BY HireDate, EmployeeID) AS next_sal
    FROM dbo.lulutestEmployees
```
<img width="544" height="276" alt="image" src="https://github.com/user-attachments/assets/fccffc67-da70-4b51-a3a5-5a7179be3b05" />




