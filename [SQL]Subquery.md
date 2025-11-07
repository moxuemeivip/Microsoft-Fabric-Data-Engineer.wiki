### SQL子查询（Subquery）介绍


#### 核心知识点
1. **定义**：嵌套在其他SQL语句（如`SELECT`、`INSERT`、`UPDATE`、`DELETE`）中的查询，也称为“内部查询”，外部的查询称为“主查询”。
2. **作用**：通过子查询获取中间结果，为主查询提供过滤条件、数据源或计算值。
3. **分类**：
   - **按位置**：`SELECT`子句中（作为列值）、`FROM`子句中（作为临时表）、`WHERE`/`HAVING`子句中（作为过滤条件）。
   - **按结果行数**：标量子查询（返回1行1列）、行子查询（返回1行多列）、列子查询（返回多行1列）、表子查询（返回多行多列）。
4. **执行顺序**：先执行子查询，再将结果传递给主查询。
5. **关键字关联**：常用`IN`、`NOT IN`、`EXISTS`、`NOT EXISTS`、`=`、`>`等连接子查询与主查询。


### 电商BI场景示例
以电商订单分析为例，我们创建3张表：`users`（用户）、`orders`（订单）、`products`（商品），并通过子查询实现典型分析场景。


#### 步骤1：创建表并插入数据
```sql
-- 1. 用户表（用户ID、姓名、注册时间）
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    user_name NVARCHAR(50),
    register_time DATE
);

-- 2. 商品表（商品ID、商品名称、类别、单价）
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name NVARCHAR(100),
    category NVARCHAR(50),
    price DECIMAL(10,2)
);

-- 3. 订单表（订单ID、用户ID、商品ID、订单金额、下单时间）
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    product_id INT,
    amount DECIMAL(10,2),
    order_time DATETIME,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- 插入样例数据
INSERT INTO users VALUES
(1, N'张三', '2023-01-15'),
(2, N'李四', '2023-02-20'),
(3, N'王五', '2023-03-10'),
(4, N'赵六', '2023-04-05');

INSERT INTO products VALUES
(101, N'无线耳机', N'电子', 299.00),
(102, N'机械键盘', N'电子', 499.00),
(103, N'纯棉T恤', N'服饰', 99.00),
(104, N'运动鞋', N'服饰', 399.00);

INSERT INTO orders VALUES
(1001, 1, 101, 299.00, '2023-05-01 10:30:00'),
(1002, 1, 103, 99.00, '2023-05-10 14:20:00'),
(1003, 2, 102, 499.00, '2023-05-02 09:15:00'),
(1004, 3, 104, 399.00, '2023-05-05 16:40:00'),
(1005, 3, 101, 299.00, '2023-05-12 11:00:00'),
(1006, 4, 103, 99.00, '2023-05-08 15:30:00');
```

```SQL
SELECT * FROM users;

SELECT * FROM products;

SELECT * FROM orders;
```
<img width="400" height="410" alt="image" src="https://github.com/user-attachments/assets/72e21541-e5fe-43bf-968b-b7d3fdc487bb" /><br>


#### 步骤2：子查询示例（结合电商BI场景）

##### 场景1：`WHERE`子句中的列子查询（筛选符合条件的记录）
**需求**：查询“电子类”商品的所有订单信息（用子查询先获取电子类商品ID）。

```sql
-- 子查询：获取电子类商品的ID（返回多行1列）
SELECT product_id FROM products WHERE category = N'电子';

-- 主查询：筛选订单中商品ID在电子类中的记录
SELECT * FROM orders 
WHERE product_id IN (
    SELECT product_id FROM products WHERE category = N'电子'
);
```

**结果**：
| order_id | user_id | product_id | amount | order_time          |
|----------|---------|------------|--------|---------------------|
| 1001     | 1       | 101        | 299.00 | 2023-05-01 10:30:00 |
| 1003     | 2       | 102        | 499.00 | 2023-05-02 09:15:00 |
| 1005     | 3       | 101        | 299.00 | 2023-05-12 11:00:00 |

**说明**：子查询先筛选出电子类商品的`product_id`（101、102），主查询通过`IN`关键字匹配这些ID的订单。


##### 场景2：`SELECT`子句中的标量子查询（作为列值）
**需求**：查询每个订单的信息，并显示该订单商品的类别（用子查询获取单个商品的类别）。

```sql
SELECT 
    order_id,
    user_id,
    product_id,
    -- 子查询：根据商品ID获取类别（返回1行1列）
    (SELECT category FROM products p WHERE p.product_id = o.product_id) AS product_category,
    amount
FROM orders o;
```

**结果**：
| order_id | user_id | product_id | product_category | amount |
|----------|---------|------------|------------------|--------|
| 1001     | 1       | 101        | 电子             | 299.00 |
| 1002     | 1       | 103        | 服饰             | 99.00  |
| 1003     | 2       | 102        | 电子             | 499.00 |
| 1004     | 3       | 104        | 服饰             | 399.00 |
| 1005     | 3       | 101        | 电子             | 299.00 |
| 1006     | 4       | 103        | 服饰             | 99.00  |

**说明**：子查询为每行订单返回对应的商品类别（1行1列），作为新列`product_category`。


##### 场景3：`FROM`子句中的表子查询（作为临时表）
**需求**：分析每个用户的总消费金额，并筛选出总消费超过500元的用户（用子查询先计算用户总消费）。

```sql
-- 子查询：计算每个用户的总消费（返回多行多列，作为临时表）
SELECT user_id, SUM(amount) AS total_spend 
FROM orders 
GROUP BY user_id;

-- 主查询：筛选总消费超过500元的用户，并关联用户名
SELECT 
    t.user_id,
    u.user_name,
    t.total_spend
FROM (
    SELECT user_id, SUM(amount) AS total_spend 
    FROM orders 
    GROUP BY user_id
) t
JOIN users u ON t.user_id = u.user_id
WHERE t.total_spend > 500;
```

**结果**：
| user_id | user_name | total_spend |
|---------|-----------|-------------|
| 1       | 王五      | 698.00      | （注：此处示例数据中王五总消费为399+299=698）

**说明**：子查询先按用户分组计算总消费（临时表`t`），主查询关联用户表获取用户名，并筛选总消费超500的用户。


##### 场景4：`EXISTS`子查询（判断存在性）
**需求**：查询“至少购买过1次电子类商品”的用户名单（用`EXISTS`判断存在性）。

```sql
SELECT u.user_id, u.user_name 
FROM users u
WHERE EXISTS (
    -- 子查询：判断该用户是否有电子类商品的订单
    SELECT 1 
    FROM orders o
    JOIN products p ON o.product_id = p.product_id
    WHERE o.user_id = u.user_id 
      AND p.category = N'电子'
);
```

**结果**：
| user_id | user_name |
|---------|-----------|
| 1       | 张三      |
| 2       | 李四      |
| 3       | 王五      |

**说明**：`EXISTS`子查询不关心返回值，只判断“是否存在满足条件的记录”。若子查询返回至少1行，`EXISTS`为`TRUE`，主查询保留该用户。


##### 场景5：关联子查询（子查询依赖主查询的字段）
**需求**：查询每个商品类别中，订单金额超过该类别平均金额的订单（子查询依赖主查询的`category`字段）。

```sql
SELECT 
    o.order_id,
    p.category,
    o.amount
FROM orders o
JOIN products p ON o.product_id = p.product_id
WHERE o.amount > (
    -- 子查询：计算当前商品类别的平均订单金额（依赖主查询的p.category）
    SELECT AVG(amount) 
    FROM orders o2
    JOIN products p2 ON o2.product_id = p2.product_id
    WHERE p2.category = p.category
);
```

**结果**：
| order_id | category | amount |
|----------|----------|--------|
| 1003     | 电子     | 499.00 | （电子类平均金额：(299+499+299)/3≈365.67，499>365.67）
| 1004     | 服饰     | 399.00 | （服饰类平均金额：(99+399+99)/3≈199，399>199）

**说明**：子查询中的`p2.category = p.category`关联主查询的类别字段，实现“按类别分别计算平均值”。

```SQL
SELECT * FROM products;

SELECT * FROM orders;

SELECT *
FROM orders o2
JOIN products p2 ON o2.product_id = p2.product_id;

SELECT AVG(amount) AS AVG_amount
FROM orders o2
JOIN products p2 ON o2.product_id = p2.product_id
GROUP BY p2.category;

SELECT 
    o.order_id,
    p.category,
    o.amount
FROM orders o
JOIN products p ON o.product_id = p.product_id
WHERE o.amount > (
    -- 子查询：计算当前商品类别的平均订单金额（依赖主查询的p.category）
    SELECT AVG(amount) 
    FROM orders o2
    JOIN products p2 ON o2.product_id = p2.product_id
    WHERE p2.category = p.category
);

```
<img width="678" height="527" alt="image" src="https://github.com/user-attachments/assets/37f2090a-88de-4483-baf3-7541da46b360" /><br>


### 子查询核心价值总结
1. **逻辑拆分**：将复杂查询拆分为子查询和主查询，降低理解难度（如先计算用户总消费，再筛选高价值用户）。
2. **动态条件**：通过子查询生成动态过滤条件（如“电子类商品ID”可能随商品表更新而变化）。
3. **灵活性**：适用于多种场景（筛选、计算列、临时表、存在性判断等），是电商BI中用户分层、商品分析、订单筛选的常用工具。

通过子查询，可高效实现“先聚合后筛选”“按关联条件过滤”等电商分析场景，避免多次查询或复杂的多表连接。