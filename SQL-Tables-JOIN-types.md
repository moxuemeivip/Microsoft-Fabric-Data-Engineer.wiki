Understandable diagram(From Power BI):

<img width="848" height="362" alt="image" src="https://github.com/user-attachments/assets/a862aabe-440c-4a9a-8aec-a61243e3260e" />

<img width="531" height="147" alt="image" src="https://github.com/user-attachments/assets/3cb70909-a93a-4c8e-88b3-362eb2fdafd9" />


<img width="540" height="152" alt="image" src="https://github.com/user-attachments/assets/b111dd27-c742-479d-acd6-c42f365b5682" />

<img width="627" height="182" alt="image" src="https://github.com/user-attachments/assets/e0210ffb-6a95-4678-8f95-495698823f8b" />

[tables for merging](https://learn.microsoft.com/en-us/power-query/merge-queries-overview#identify-tables-for-merging)


SQL Server Joins:

<img width="614" height="807" alt="image" src="https://github.com/user-attachments/assets/1573bc71-1831-485f-bf16-2ccb771bd90f" />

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
<img width="92" height="218" alt="image" src="https://github.com/user-attachments/assets/2dea6ce3-58d3-4c9e-8f9c-92ebc7ca5415" />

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

<img width="200" height="542" alt="image" src="https://github.com/user-attachments/assets/2728b89d-8d9b-470c-b668-dda072b95b56" />



INNER JOIN: Returns rows with matching values in both tables

<img width="115" height="108" alt="image" src="https://github.com/user-attachments/assets/c88353d3-1a9f-41dd-baa4-2a46b8e1b5fb" />


```SQL
SELECT e.id, e.name, d.department_name
FROM lulutestemployees e
INNER JOIN lulutestdepartments d on d.emp_id= e.id;
```

<img width="210" height="538" alt="image" src="https://github.com/user-attachments/assets/ccf3ffae-f50b-406f-be4a-874b4a0d4c9b" />


LEFT (OUTER) JOIN: Returns all rows from the left table and matched rows from the right table. Unmatched rows in the right table are filled with NULL

<img width="115" height="114" alt="image" src="https://github.com/user-attachments/assets/cc187d2c-3504-4b72-9dc9-48e625898001" />


```SQL
SELECT e.id, e.name, d.department_name
FROM lulutestemployees e
LEFT OUTER JOIN lulutestdepartments d on d.emp_id= e.id;

-- OR
SELECT e.id, e.name, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutestdepartments d on d.emp_id= e.id;
```

<img width="213" height="617" alt="image" src="https://github.com/user-attachments/assets/0cc5dca9-2e00-4c45-8bc8-e9f6b7d159a4" />


RIGHT (OUTER) JOIN: Returns all rows from the right table and matched rows from the left table.

<img width="117" height="112" alt="image" src="https://github.com/user-attachments/assets/bae3af3f-b403-4c4e-96e7-061e1951c84c" />


```SQL
INSERT INTO lulutestdepartments (emp_id, department_name)
VALUES (11, 'HR'), (12, 'Finance'), (13, 'IT'), (14, 'Marketing'), (14, 'Sales')

SELECT * FROM dbo.lulutestdepartments
```

<img width="196" height="653" alt="image" src="https://github.com/user-attachments/assets/f221b2bb-400d-46b3-8dc8-60bb7592f6cb" />


```SQL
SELECT d.emp_id,d.department_name,e.id, e.name
FROM lulutestemployees e
RIGHT JOIN lulutestdepartments d on d.emp_id= e.id;

--OR
SELECT d.emp_id,d.department_name,e.id, e.name
FROM lulutestemployees e
RIGHT OUTER JOIN lulutestdepartments d on d.emp_id= e.id;
```

<img width="288" height="653" alt="image" src="https://github.com/user-attachments/assets/24103c69-9448-4a00-986a-dfc053733913" />

FULL (OUTER) JOIN: Combines results of both LEFT and RIGHT joins, returning all rows from both tables with NULL for unmatched rows.

<img width="115" height="113" alt="image" src="https://github.com/user-attachments/assets/60718861-0d68-46bd-bd86-9242d1507b5a" />


```SQL
SELECT e.id, e.name,d.emp_id,d.department_name
FROM lulutestemployees e
FULL OUTER JOIN lulutestdepartments d on d.emp_id= e.id;

--OR
SELECT e.id, e.name,d.emp_id,d.department_name
FROM lulutestemployees e
FULL JOIN lulutestdepartments d on d.emp_id= e.id;
```
<img width="290" height="716" alt="image" src="https://github.com/user-attachments/assets/e1dfe7c9-1137-454a-a682-50d237a97863" />

CROSS JOIN: Produces a Cartesian product of two tables


```SQL
SELECT e.id, e.name,d.emp_id,d.department_name
FROM lulutestemployees e
CROSS JOIN lulutestdepartments d;
```
Result with: 10rows x 32rows = 320rows

<img width="336" height="648" alt="image" src="https://github.com/user-attachments/assets/c6940421-9b84-4873-bbe9-e7f096ed8fe2" />
<img width="330" height="611" alt="image" src="https://github.com/user-attachments/assets/d1b3ccad-c8e3-4e87-969f-868f2ac56d48" />
<img width="326" height="643" alt="image" src="https://github.com/user-attachments/assets/618017e4-c627-4876-b0a8-a07b760d2db7" />


***

Question:

Max rows after joining 10 rows x 10 rows(LEFT JOIN)? 100rows

<img width="743" height="220" alt="image" src="https://github.com/user-attachments/assets/e1f8c27e-3240-417c-bd36-a4abcf27148f" />


```SQL
SELECT * FROM lulutestemployees
```
<img width="130" height="233" alt="image" src="https://github.com/user-attachments/assets/21f82c94-0713-4e2e-a668-da6f3c13c52b" />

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
<img width="189" height="213" alt="image" src="https://github.com/user-attachments/assets/a52fd0c9-6f48-4762-9540-fe64ed63dc9b" />


```SQL
SELECT e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d on d.emp_id= e.id;
```
<img width="273" height="408" alt="image" src="https://github.com/user-attachments/assets/7073858f-661c-48c0-9179-d09ea648d245" />


```SQL
SELECT e.id, e.name,d.emp_id, d.department_name
FROM lulutestemployees e
LEFT JOIN lulutest01departments d 
on 1 = 1;
```
<img width="405" height="635" alt="image" src="https://github.com/user-attachments/assets/d4b42725-1c82-49d3-85a9-fbbb2ca3a027" />

```SQL
SELECT d.emp_id, d.department_name,e.id, e.name
FROM lulutestemployees e
RIGHT JOIN lulutest01departments d 
on 1 = 1;
```
<img width="401" height="633" alt="image" src="https://github.com/user-attachments/assets/74d4e32d-9777-4d4d-b9db-fc58cab5d144" />












