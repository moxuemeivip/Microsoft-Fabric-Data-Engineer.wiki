在SQL中，公共表达式（Common Table Expression，简称CTE）是一种临时的结果集，用于简化复杂查询、提高代码可读性和可维护性。它仅在查询执行期间存在，类似于子查询，但结构更清晰，且支持递归操作（这是子查询无法实现的）。


### **CTE的基本语法**
CTE的定义使用 `WITH` 子句，语法如下：
```sql
WITH cte_name (column1, column2, ...) AS (
    -- CTE的查询逻辑（返回结果集）
    SELECT ... 
)
-- 主查询（使用CTE）
SELECT ... FROM cte_name;
```

- `cte_name`：自定义的CTE名称，需唯一。
- 括号中的列名（可选）：指定CTE结果集的列名，若省略则默认使用查询中的列名。
- 主查询：必须紧跟在CTE定义后，且必须使用该CTE（否则会报错）。


### **CTE的分类**
CTE分为两类：**非递归CTE** 和 **递归CTE**。

#### 1. 非递归CTE
最常用的形式，用于替代复杂子查询，使逻辑更清晰。

**示例**：  
查询每个部门的平均工资，并筛选出平均工资高于5000的部门：
```sql
WITH dept_avg_salary AS (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY dept_id
)
SELECT dept_id, avg_salary
FROM dept_avg_salary
WHERE avg_salary > 5000;
```


#### 2. 递归CTE
递归CTE包含两部分，通过 `UNION ALL` 连接：
- **锚点成员（Anchor Member）**：初始查询，返回基础结果集（非递归部分）。
- **递归成员（Recursive Member）**：引用自身CTE的查询，用于迭代处理锚点成员的结果，直到无新数据返回。

**语法**：
```sql
WITH RECURSIVE cte_name AS (
    -- 锚点成员（初始查询）
    SELECT ... 
    UNION ALL
    -- 递归成员（引用CTE自身）
    SELECT ... FROM cte_name WHERE ...
)
SELECT ... FROM cte_name;
```

**适用场景**：处理具有层级结构的数据，如组织结构、菜单树、评论回复等。

**示例**：  
假设表 `employees` 中包含员工ID（`id`）和其上级ID（`manager_id`），查询所有员工的层级关系：
```sql
WITH RECURSIVE emp_hierarchy AS (
    -- 锚点成员：顶级管理者（无上级，manager_id为NULL）
    SELECT id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- 递归成员：查询下属（引用自身emp_hierarchy）
    SELECT e.id, e.name, e.manager_id, eh.level + 1 AS level
    FROM employees e
    INNER JOIN emp_hierarchy eh ON e.manager_id = eh.id
)
SELECT * FROM emp_hierarchy ORDER BY level;
```


### **CTE的特点**
1. **临时性**：仅在当前查询中有效，查询结束后自动消失，不占用物理存储。
2. **可读性**：将复杂逻辑拆分为CTE，代码结构更清晰。
3. **可复用性**：在主查询中可多次引用同一个CTE（优于子查询需重复编写）。
4. **支持递归**：递归CTE是处理层级数据的高效方式。
5. **适用范围**：几乎所有支持SQL标准的数据库（如MySQL 8.0+、PostgreSQL、SQL Server、Oracle等）都支持CTE。


### **CTE与子查询的区别**
- **可读性**：CTE的逻辑更直观，尤其适合多层嵌套的场景。
- **递归能力**：CTE支持递归，子查询不支持。
- **复用性**：CTE可在主查询中多次引用，子查询每次使用需重新编写。
- **执行计划**：多数数据库对CTE和子查询的优化类似，但复杂场景下CTE可能更高效。


通过合理使用CTE，能有效简化复杂查询，尤其是处理层级数据时，递归CTE几乎是不可替代的工具。