在SQL中，窗口函数（Window Function）是一种特殊的函数，它可以在一组与当前行相关的行上执行计算，同时不改变原始表的行数（与`GROUP BY`的聚合不同，`GROUP BY`会将多行合并为一行）。窗口函数能高效实现排名、分组内聚合、移动计算等场景，极大简化复杂查询逻辑。


### **窗口函数的基本语法**
窗口函数的核心是通过 `OVER()` 子句定义“窗口”（即要计算的行集合），语法结构如下：
```sql
函数名(参数) OVER (
    [PARTITION BY 列1, 列2, ...]  -- 可选：按指定列分组，每组单独计算
    [ORDER BY 列3 [ASC|DESC], ...]  -- 可选：组内按指定列排序
    [ROWS|RANGE BETWEEN 边界1 AND 边界2]  -- 可选：进一步限定窗口范围（如前N行到当前行）
)
```

- **函数名**：可以是聚合函数（如`SUM()`、`AVG()`）或专用窗口函数（如`RANK()`、`ROW_NUMBER()`）。
- **OVER()**：定义“窗口”的范围，决定函数作用于哪些行。


### **窗口函数的分类**
窗口函数主要分为两类：


#### 1. 聚合类窗口函数
将常规聚合函数（如`SUM`、`AVG`、`COUNT`、`MAX`、`MIN`）用于`OVER()`子句中，实现“分组内聚合但不合并行”的效果。

**示例**：  
假设有表`sales`（包含`region`地区、`month`月份、`amount`销售额），查询每个地区每月的销售额，以及该地区截至当月的累计销售额：
```sql
SELECT 
    region,
    month,
    amount,
    SUM(amount) OVER (PARTITION BY region ORDER BY month) AS cumulative_sales
FROM sales;
```
- `PARTITION BY region`：按地区分组，每个地区单独计算累计销售额。
- `ORDER BY month`：组内按月份排序，累计范围从组内第一行到当前行。


#### 2. 专用窗口函数
专为窗口计算设计的函数，常用的有：

| 函数              | 作用                                                                 |
|-------------------|----------------------------------------------------------------------|
| `ROW_NUMBER()`    | 为每行分配唯一序号（组内从1开始，即使值相同也不重复）。               |
| `RANK()`          | 排名（若有相同值，会跳过后续名次，如1,1,3...）。                      |
| `DENSE_RANK()`    | 密集排名（若有相同值，不跳过后续名次，如1,1,2...）。                  |
| `NTILE(n)`        | 将组内数据分为n个桶，返回每行所在的桶编号（平均分配，不均时前几个桶多1行）。 |
| `LAG(col, n)`     | 返回当前行的前n行的`col`值（默认n=1）。                               |
| `LEAD(col, n)`    | 返回当前行的后n行的`col`值（默认n=1）。                               |
| `FIRST_VALUE(col)`| 返回组内第一行的`col`值。                                             |
| `LAST_VALUE(col)` | 返回组内当前窗口最后一行的`col`值。                                   |

我们创建一个员工薪资表emp_salary，包含部门 ID、员工姓名和薪资：  
```SQL
-- 创建表
CREATE TABLE emp_salary (
    dept_id INT,       -- 部门ID
    emp_name NVARCHAR(50),  -- 员工姓名
    salary INT         -- 薪资
);

-- 插入带中文名的数据，注意使用N前缀
INSERT INTO emp_salary (dept_id, emp_name, salary)
VALUES 
(10, N'张三', 8000),
(10, N'李四', 9000),
(10, N'王五', 9000),
(20, N'赵六', 7000),
(20, N'孙七', 6000),
(20, N'周八', 8000);
```


**示例**： 
基于之前创建的`emp_salary`表（部门、员工、薪资数据），我们为每个常用窗口函数提供具体示例，包含执行语句和结果说明。

```sql
-- 查看表数据
SELECT * FROM emp_salary;
```
数据如下：

| dept_id | emp_name | salary |
|---------|----------|--------|
| 10      | 张三     | 8000   |
| 10      | 李四     | 9000   |
| 10      | 王五     | 9000   |
| 20      | 赵六     | 7000   |
| 20      | 孙七     | 6000   |
| 20      | 周八     | 8000   |


### 1. ROW_NUMBER()
**作用**：为每个分组内的行分配唯一序号（从1开始，即使值相同也不重复）。

```sql
SELECT 
    dept_id,
    emp_name,
    salary,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS row_num
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | row_num |
|---------|----------|--------|---------|
| 10      | 李四     | 9000   | 1       |  -- 10部门薪资最高，序号1
| 10      | 王五     | 9000   | 2       |  -- 同薪资但序号+1（唯一）
| 10      | 张三     | 8000   | 3       |
| 20      | 周八     | 8000   | 1       |  -- 20部门薪资最高，序号1
| 20      | 赵六     | 7000   | 2       |
| 20      | 孙七     | 6000   | 3       |

**说明**：按部门分组（`PARTITION BY dept_id`），每组内按薪资降序排序，即使薪资相同（如李四和王五），序号也严格递增。


### 2. RANK()
**作用**：对分组内的行排名，相同值会并列，且会跳过后续名次（如1,1,3）。

```sql
SELECT 
    dept_id,
    emp_name,
    salary,
    RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | rank |
|---------|----------|--------|------|
| 10      | 李四     | 9000   | 1    |  -- 并列第1
| 10      | 王五     | 9000   | 1    |  -- 并列第1
| 10      | 张三     | 8000   | 3    |  -- 跳过第2名（因前2人并列第1）
| 20      | 周八     | 8000   | 1    |
| 20      | 赵六     | 7000   | 2    |
| 20      | 孙七     | 6000   | 3    |

**说明**：10部门中，李四和王五薪资相同，均为第1名，后续的张三直接排第3名（跳过第2名）。


### 3. DENSE_RANK()
**作用**：密集排名，相同值并列，但不跳过后续名次（如1,1,2）。

```sql
SELECT 
    dept_id,
    emp_name,
    salary,
    DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dense_rank
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | dense_rank |
|---------|----------|--------|------------|
| 10      | 李四     | 9000   | 1          |  -- 并列第1
| 10      | 王五     | 9000   | 1          |  -- 并列第1
| 10      | 张三     | 8000   | 2          |  -- 不跳过第2名
| 20      | 周八     | 8000   | 1          |
| 20      | 赵六     | 7000   | 2          |
| 20      | 孙七     | 6000   | 3          |

**说明**：10部门中，张三在两个并列第1名之后，直接排第2名（不跳过），与`RANK()`的核心区别。


### 4. NTILE(n)
**作用**：将分组内的行平均分配到`n`个桶中，返回每行所在的桶编号（不均分时前几个桶多1行）。

```sql
-- 将每个部门的员工分为2个桶
SELECT 
    dept_id,
    emp_name,
    salary,
    NTILE(2) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS tile
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | tile |
|---------|----------|--------|------|
| 10      | 李四     | 9000   | 1    |  -- 10部门共3人，桶1分2人，桶2分1人
| 10      | 王五     | 9000   | 1    |
| 10      | 张三     | 8000   | 2    |
| 20      | 周八     | 8000   | 1    |  -- 20部门共3人，桶1分2人，桶2分1人
| 20      | 赵六     | 7000   | 1    |
| 20      | 孙七     | 6000   | 2    |

**说明**：每个部门3人分2个桶，3不能被2整除，因此前1个桶多1行（2人），后1个桶1人。


### 5. LAG(col, n)
**作用**：返回当前行的前`n`行的`col`值（默认`n=1`，无对应行则返回`NULL`）。

```sql
-- 查询每个员工的薪资，以及同部门前1名员工的薪资（按薪资降序）
SELECT 
    dept_id,
    emp_name,
    salary,
    LAG(salary, 1) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS prev_salary
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | prev_salary |
|---------|----------|--------|-------------|
| 10      | 李四     | 9000   | NULL        |  -- 第1行无前序行，返回NULL
| 10      | 王五     | 9000   | 9000        |  -- 前1行是李四，薪资9000
| 10      | 张三     | 8000   | 9000        |  -- 前1行是王五，薪资9000
| 20      | 周八     | 8000   | NULL        |  -- 第1行无前序行
| 20      | 赵六     | 7000   | 8000        |  -- 前1行是周八，薪资8000
| 20      | 孙七     | 6000   | 7000        |  -- 前1行是赵六，薪资7000

**说明**：`LAG(salary, 1)`获取同部门中“按薪资降序排序后，当前员工的前一位员工薪资”。


### 6. LEAD(col, n)
**作用**：返回当前行的后`n`行的`col`值（默认`n=1`，无对应行则返回`NULL`）。

```sql
-- 查询每个员工的薪资，以及同部门后1名员工的薪资（按薪资降序）
SELECT 
    dept_id,
    emp_name,
    salary,
    LEAD(salary, 1) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS next_salary
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | next_salary |
|---------|----------|--------|-------------|
| 10      | 李四     | 9000   | 9000        |  -- 后1行是王五，薪资9000
| 10      | 王五     | 9000   | 8000        |  -- 后1行是张三，薪资8000
| 10      | 张三     | 8000   | NULL        |  -- 最后1行无后续行，返回NULL
| 20      | 周八     | 8000   | 7000        |  -- 后1行是赵六，薪资7000
| 20      | 赵六     | 7000   | 6000        |  -- 后1行是孙七，薪资6000
| 20      | 孙七     | 6000   | NULL        |  -- 最后1行无后续行

**说明**：与`LAG`相反，`LEAD`获取同部门中“按薪资降序排序后，当前员工的后一位员工薪资”。


### 7. FIRST_VALUE(col)
**作用**：返回分组内排序后的第一行的`col`值。

```sql
-- 查询每个部门薪资最高的员工姓名（分组内第一行）
SELECT 
    dept_id,
    emp_name,
    salary,
    FIRST_VALUE(emp_name) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS first_emp
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | first_emp |
|---------|----------|--------|-----------|
| 10      | 李四     | 9000   | 李四      |  -- 分组内第一行是李四
| 10      | 王五     | 9000   | 李四      |  -- 同组所有行都返回第一行的姓名
| 10      | 张三     | 8000   | 李四      |
| 20      | 周八     | 8000   | 周八      |  -- 分组内第一行是周八
| 20      | 赵六     | 7000   | 周八      |
| 20      | 孙七     | 6000   | 周八      |

**说明**：每个部门内按薪资降序排序后，第一行是薪资最高的员工，`FIRST_VALUE`返回该员工姓名，且同组所有行都显示这个值。


### 8. LAST_VALUE(col)
**作用**：返回分组内排序后“当前窗口范围”最后一行的`col`值（默认范围是从第一行到当前行）。

```sql
-- 查询每个部门中，截至当前员工的最后一位员工姓名（按薪资降序）
SELECT 
    dept_id,
    emp_name,
    salary,
    LAST_VALUE(emp_name) OVER (PARTITION BY dept_id ORDER BY salary DESC) AS last_emp
FROM emp_salary;
```

**结果**：
| dept_id | emp_name | salary | last_emp |
|---------|----------|--------|----------|
| 10      | 李四     | 9000   | 李四      |  -- 仅当前行，最后一行是自己
| 10      | 王五     | 9000   | 王五      |  -- 范围：李四+王五，最后一行是王五
| 10      | 张三     | 8000   | 张三      |  -- 范围：李四+王五+张三，最后一行是张三
| 20      | 周八     | 8000   | 周八      |
| 20      | 赵六     | 7000   | 赵六      |
| 20      | 孙七     | 6000   | 孙七      |

**说明**：默认窗口范围是“从分组第一行到当前行”，因此每行的`LAST_VALUE`是截至当前行的最后一位员工（随行数增加而变化）。

ROWS or RANGE clause: Defines the window frame within the partition. You must explicitly define the frame to get the true last value, since the default frame ends at the current row. Use ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING to include all rows in the partition  
```SQL
-- 查询每个部门中，最后一位员工姓名（按薪资降序）
SELECT 
    dept_id,
    emp_name,
    salary,
    LAST_VALUE(emp_name) OVER (
        PARTITION BY dept_id 
        ORDER BY salary DESC 
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_emp
FROM emp_salary;
```
**结果**：  
<img width="248" height="135" alt="image" src="https://github.com/user-attachments/assets/26dfb072-775d-4887-ba25-e8ffbec39327" /><br>


#### 总结
这些窗口函数的核心价值是：**在保留原始数据行的同时，对“分组内的相关行”进行计算**，无需通过复杂的子查询或连接。实际使用时，可根据需求组合`PARTITION BY`（分组）、`ORDER BY`（排序）和窗口范围（`ROWS/RANGE`），灵活解决排名、对比、聚合等问题。

**more示例**： 
对员工表`employees`按部门分组，计算每个员工的薪资排名：
```sql
SELECT 
    dept_id,
    emp_name,
    salary,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS Row_Number_Value,
    RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS Rank_Value,
    DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS Dense_Rank_Value
FROM emp_salary;
```
则结果中：
- `Row_Number_Value` 为 1,2,3（序号唯一）；
- `Rank_Value` 为 1,1,3（相同薪资并列第1，跳过第2）；
- `Dense_Rank_Value` 为 1,1,2（相同薪资并列第1，不跳过第2）。

<img width="509" height="168" alt="image" src="https://github.com/user-attachments/assets/caa0c0da-b509-427d-8974-a6ac50167562" /><br>


### **窗口范围的限定（ROWS/RANGE）**
`OVER()` 中可通过 `ROWS` 或 `RANGE` 进一步缩小窗口范围（默认是从组内第一行到当前行），常用场景：移动平均值、前后N行比较等。

**示例**：  
计算每个员工及其前后1名同事的平均薪资（按薪资排序）：
```sql
SELECT 
    emp_name,
    salary,
    AVG(salary) OVER (
        ORDER BY salary
        ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING  -- 前1行到后1行
    ) AS avg_3rows
FROM emp_salary;
```
- `1 PRECEDING`：当前行的前1行；
- `1 FOLLOWING`：当前行的后1行；
- 若结合 `PARTITION BY`，则在每个分组内单独计算。

<img width="244" height="163" alt="image" src="https://github.com/user-attachments/assets/bc853d1f-a059-4b03-88d0-e4ae390aa023" /><br>



### **窗口函数的特点**
1. **不减少行数**：与`GROUP BY`不同，窗口函数计算后仍保留原始表的所有行。
2. **分组内计算**：通过`PARTITION BY`实现类似“分组”的逻辑，但每组内的每行都能获得计算结果。
3. **支持排序和范围限定**：可对组内数据排序，并精确控制计算范围（如移动窗口）。
4. **兼容性**：主流数据库（MySQL 8.0+、PostgreSQL、SQL Server、Oracle等）均支持窗口函数。


### **窗口函数 vs 聚合函数**
- **聚合函数**（如`GROUP BY SUM()`）：将分组内的多行合并为一行，返回聚合结果。
- **窗口函数**（如`SUM() OVER(PARTITION BY ...)`）：分组内的每行都返回一个聚合结果，不合并行。


窗口函数特别适合解决“在分组中进行排名、计算累计值、比较相邻行”等问题，能大幅简化传统需要多表连接或子查询的复杂逻辑，是SQL进阶的核心技能之一。  
<img width="1754" height="617" alt="image" src="https://github.com/user-attachments/assets/55306a27-ec7a-4860-995f-cf855f3e6c52" /><br>
