Window functions (LAG/LEAD/FIRST_VALUE/SUM() OVER, etc.) can look “across” rows, but they can’t do a key-based lookup like “give me the row whose EmployeeID = this row’s ManagerID.” For that, the natural (and simplest/fastest) solution is a self‑join.

Here're some user scenarios for self-join.


Data preparation:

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

```

```SQL
-- Clear any old manager links
UPDATE dbo.lulutestEmployees SET ManagerID = NULL;

-- Henry (Sales Manager) manages Frank & Grace (Sales)
UPDATE e
SET ManagerID = m.EmployeeID
FROM dbo.lulutestEmployees e
JOIN dbo.lulutestEmployees m ON m.Email = N'henry.zhao@example.com'
WHERE e.Email IN (N'frank.martin@example.com', N'grace.nguyen@example.com');

-- Bob (HR Generalist) manages Alice, Carol, Leo (HR)
UPDATE e
SET ManagerID = m.EmployeeID
FROM dbo.lulutestEmployees e
JOIN dbo.lulutestEmployees m ON m.Email = N'bob.smith@example.com'
WHERE e.Email IN (N'alice.johnson@example.com', N'carol.lee@example.com', N'leo.garcia@example.com');

-- Emma (Senior Software Engineer) manages Dave & Karen (IT)
UPDATE e
SET ManagerID = m.EmployeeID
FROM dbo.lulutestEmployees e
JOIN dbo.lulutestEmployees m ON m.Email = N'emma.davis@example.com'
WHERE e.Email IN (N'dave.kim@example.com', N'karen.patel@example.com');

-- Jack (Senior Financial Analyst) manages Irene (Finance)
UPDATE e
SET ManagerID = m.EmployeeID
FROM dbo.lulutestEmployees e
JOIN dbo.lulutestEmployees m ON m.Email = N'jack.wilson@example.com'
WHERE e.Email IN (N'irene.chen@example.com');

-- Quick check
SELECT EmployeeID, FullName, Department, JobTitle, ManagerID
FROM dbo.lulutestEmployees
ORDER BY Department, ManagerID, FullName;
```
<img width="491" height="277" alt="image" src="https://github.com/user-attachments/assets/bc170060-8724-4520-8e61-3517f9247477" />


***

1) Employee → Manager Listing (classic self‑join)

User scenario: HR needs a list of employees with their manager’s name/title for reporting or access reviews.

```SQL
SELECT
    e.EmployeeID,
    e.FullName       AS Employee,
    e.Department,
    e.JobTitle,
	e.ManagerID,
    m.FullName       AS Manager,
    m.JobTitle       AS ManagerTitle
FROM dbo.lulutestemployees AS e
LEFT JOIN dbo.lulutestemployees AS m
    ON e.ManagerID = m.EmployeeID
ORDER BY e.Department, Manager, e.FullName;
```
What you’ll see: Every employee with their manager (NULL if top‑level)

<img width="687" height="274" alt="image" src="https://github.com/user-attachments/assets/e1811c76-4c0f-4ef5-bf67-a8daf01456e3" />

***
2) Manager → Direct Reports (grouped)

User scenario: A manager wants to see all their direct reports in one row (for a status review).


```SQL
-- Requires SQL Server 2017+ for STRING_AGG
SELECT
    m.FullName AS Manager,
    m.Department,
    STRING_AGG(e.FullName, ', ') WITHIN GROUP (ORDER BY e.FullName) AS DirectReports
FROM dbo.lulutestemployees AS m
JOIN dbo.lulutestemployees AS e
    ON e.ManagerID = m.EmployeeID
GROUP BY m.FullName, m.Department
ORDER BY m.FullName;
```

What you’ll see: One row per manager with a comma‑separated list of direct reports.

<img width="380" height="125" alt="image" src="https://github.com/user-attachments/assets/3c63adb5-98b4-4959-8e60-9db6cd4971e1" />


***
3) Peer/Colleague Pairs in the Same Department (self‑join on equality)

User scenario: Build buddy lists or cross‑check team pairings for projects within a department.

```SQL
SELECT
    a.Department,
    a.FullName AS EmployeeA,
    b.FullName AS EmployeeB
FROM dbo.lulutestemployees AS a
JOIN dbo.lulutestemployees AS b
    ON a.Department = b.Department
   AND a.EmployeeID < b.EmployeeID   -- avoid duplicates & self-pair
ORDER BY a.Department, EmployeeA, EmployeeB;
```

What you’ll see: pairs of colleagues in each department.

<img width="282" height="296" alt="image" src="https://github.com/user-attachments/assets/d4f1f931-916f-4348-b9fe-3110a4ca9d44" />


***
4) Top Earner per Department (self‑anti‑join)

User scenario: Identify the highest‑paid person(s) in each department without using window functions.

```SQL
SELECT EmployeeID,FullName,Department,Salary
FROM lulutestemployees
ORDER BY Department ASC, Salary DESC;
```
<img width="342" height="268" alt="image" src="https://github.com/user-attachments/assets/9bcd0243-f039-476a-966b-2cc97ff67dd9" />


```SQL
SELECT
    e1.Department,
    e1.FullName,
    e1.JobTitle,
    e1.Salary
FROM dbo.lulutestemployees AS e1
LEFT JOIN dbo.lulutestemployees AS e2
    ON e1.Department = e2.Department
   AND e2.Salary > e1.Salary
WHERE e2.EmployeeID IS NULL
```
<img width="399" height="123" alt="image" src="https://github.com/user-attachments/assets/4b002bb9-2dae-40e9-a23a-e7b66f86c8c7" />

window-function ways to return the highest paid employee(s) per department (including ties), equivalent to above self‑anti‑join.

✅ Option 1: DENSE_RANK() (most common & clear)

Returns everyone whose salary ranks #1 within their department.

```SQL
    SELECT
        Department,
        FullName,
        JobTitle,
        Salary,
        DENSE_RANK() OVER (
            PARTITION BY Department
            ORDER BY Salary DESC
        ) AS SalaryRank
    FROM dbo.lulutestemployees
```
<img width="477" height="276" alt="image" src="https://github.com/user-attachments/assets/cf4fae38-d623-4046-9613-adcd7e260516" />


```SQL
SELECT
    Department,
    FullName,
    JobTitle,
    Salary
FROM (
    SELECT
        Department,
        FullName,
        JobTitle,
        Salary,
        DENSE_RANK() OVER (
            PARTITION BY Department
            ORDER BY Salary DESC
        ) AS SalaryRank
    FROM dbo.lulutestemployees
) AS x
WHERE x.SalaryRank = 1
ORDER BY Department, FullName;
```
<img width="395" height="121" alt="image" src="https://github.com/user-attachments/assets/0e1423ff-93c1-4189-b5f2-0aa27dc07d86" />

Notes

Handles ties naturally (all top earners get SalaryRank = 1).

Null salaries are not top (since ORDER BY Salary DESC places NULLs last in SQL Server).

✅ Option 2: MAX() OVER (PARTITION BY …) 

(compare to dept max)

```SQL
    SELECT
        Department,
        FullName,
        JobTitle,
        Salary,
        MAX(Salary) OVER (PARTITION BY Department) AS DeptMaxSalary
    FROM dbo.lulutestemployees
```
<img width="501" height="272" alt="image" src="https://github.com/user-attachments/assets/9127139b-92aa-4836-bd94-cd2417139c51" />

```SQL
SELECT
    Department,
    FullName,
    JobTitle,
    Salary
FROM (
    SELECT
        Department,
        FullName,
        JobTitle,
        Salary,
        MAX(Salary) OVER (PARTITION BY Department) AS DeptMaxSalary
    FROM dbo.lulutestemployees
) AS x
WHERE x.Salary = x.DeptMaxSalary
  OR (x.Salary IS NULL AND x.DeptMaxSalary IS NULL)  -- optional: see NULL note below
ORDER BY Department, FullName;
```
<img width="384" height="120" alt="image" src="https://github.com/user-attachments/assets/084bd82a-6057-49af-9102-41877515e041" />

🔍 How these compare to the self‑anti‑join

<img width="735" height="196" alt="image" src="https://github.com/user-attachments/assets/19fb0463-9835-4cd0-bffc-3acb0c5e0618" />


***
In SQL, what is the difference between WHERE and HAVING?

WHERE and HAVING are both used to filter records, but they serve different purposes and are used at different stages of query processing. 

🔹 WHERE Clause

Purpose: Filters rows before any grouping or aggregation.

Used with: SELECT, UPDATE, DELETE.

Cannot be used with aggregate functions like SUM(), AVG(), etc.


🔹 HAVING Clause

Purpose: Filters groups after aggregation has been performed.

Used with: GROUP BY.

Can be used with aggregate functions.

<img width="608" height="232" alt="image" src="https://github.com/user-attachments/assets/fd9dfb52-2ffb-4bba-96a1-de6e6f8fcb06" />


```SQL
SELECT Department, COUNT(*) AS employee_count
FROM lulutestemployees
GROUP BY Department
HAVING COUNT(*) > 2;
```
<img width="206" height="105" alt="image" src="https://github.com/user-attachments/assets/864edf38-4ed7-41b0-8a63-3931d22702a8" />


