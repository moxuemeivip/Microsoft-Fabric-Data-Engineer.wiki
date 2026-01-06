Analytics modeling What How and When

---

# 一、全景地图

```
Analytics Modeling
│
├─ 维度建模（Dimensional Modeling）⭐️⭐️⭐️⭐️⭐️
│   ├─ Star Schema
│   └─ Snowflake Schema
│
├─ 宽表 / One Big Table
│
└─ 语义层建模（Power BI / Looker / Sigma）
```

👉 **BI / Analytics 的核心仍然是维度建模**

---

# 二、Star Schema（星型模型）

## 1️⃣ What（是什么）

> **以“事实表”为中心，所有维度表直接连接事实表**  

```
        Dim_Product
             |
Dim_Date — Fact_Sales — Dim_Customer
             |
        Dim_Store
```

---

## 2️⃣ How（怎么建）

>Building a star schema is like setting up a microscope for your business. You need to decide how finely you want to zoom in (Grain) and what labels to attach (Dimensions). 

### Fact 表

* 记录 **可加总的业务度量**
* 粒度（Grain）非常重要

例：

```
Fact_Sales
- order_id
- order_date_key
- product_key
- customer_key
- sales_amount
- quantity
```

📏 Fact Tables: The "How" & The "Grain"
The Fact table is the **center** of the universe. It contains the metrics you want to measure (Sales Amount, Quantity, Profit).

*   **The Concept of Grain (粒度):**
    This is the **most critical** decision in dimensional modeling.
    *   **Definition:** Grain defines the **most atomic level** (the single event) that each row in your fact table represents.
    *   **Why it matters:** You can always aggregate (sum up) data from a low grain (detailed) to a high grain (summary), but you can *never* disaggregate (drill down) from a high grain to a low grain.
    *   **Example:**
        *   *Low Grain (Detailed):* **"One row per product, per store, per day."** (You can sum this up to see monthly sales).
        *   *High Grain (Summary):* **"One row per store, per month."** (You can *not* see which specific day the sale happened).

**Best Practice:** **"Get it as low as you can."**
Store data at the most detailed level possible (e.g., individual line items on a receipt, not the total receipt). This gives you maximum flexibility for future analysis.

### Dimension 表

* 描述性字段
* 扁平化（Denormalized）

例：

```
Dim_Product
- product_key
- product_name
- brand
- category
- sub_category
```

🏷️ Dimension Tables: The "Context"
Dimensions provide the context (Who, What, Where, When) for the facts.

*   **Denormalization (扁平化):**
    In a Star Schema, dimension tables are usually **denormalized**. This means you combine related data into one wide table to avoid sub-tables (which would turn it into a Snowflake Schema).
    -   **The Goal:** To improve **query speed** and make reporting easier.
    -   **How it works:** Instead of having separate tables (e.g., a Product table and a Category table), you copy the descriptive details (like "Category Name") directly into the main table.
    -   **The Trade-off:** It uses more storage space (because data is repeated), but it removes the need for complex JOIN operations, making your analytics run much faster.
*   **Surrogate Keys (代理键):**
    It is standard practice to use a meaningless numeric ID (e.g., Product_SK, Date_SK) as the primary key in dimension tables instead of the natural key (e.g., Product_Code). This makes joins faster and handles changes in dimension attributes better.

---

## 3️⃣ Why（为什么好）

| 优点      | 说明                         |
| ------- | -------------------------- |
| 简单直观    | 业务 / BI 工具都好理解             |
| 查询性能好   | 少 join                     |
| BI 工具友好 | Power BI / Sigma / Tableau |
| 指标稳定    | 粒度清晰                       |

🚀 1. Query Performance (少 Join / Fast)
*   **The Reason:** The structure is optimized for **OLAP (Online Analytical Processing)**.
*   **Mechanism:** Most queries involve scanning the large fact table once and doing simple hash joins to the small dimension tables. Because the data is denormalized, the database engine doesn't have to traverse a complex web of tables to find the answer.
*   **Result:** Aggregations (SUM, COUNT, AVG) happen very quickly.

👁️ 2. Intuitive & BI Friendly (简单直观)
*   **The Reason:** It maps directly to how business users think.
*   **Mechanism:** Business people think in terms of "Facts" (Sales) and "Dimensions" (Time, Product). Tools like **Power BI**, **Tableau**, and **Looker** are literally built to recognize this pattern. When they see a central table with spokes, they automatically suggest the correct joins.
*   **Result:** Analysts can self-serve without needing a PhD in database relationships.

📏 3. Stable Metrics (指标稳定)
*   **The Reason:** The **Grain** provides a single source of truth.
*   **Mechanism:** Because every row in the fact table represents the same level of detail, counting rows (COUNT(*)) or summing amounts (SUM(Sales)) will always be consistent.
*   **Result:** There is no confusion about whether a metric is double-counting or missing data due to complex joins.


---

## 4️⃣ When（适用场景）

✅ BI 报表  
✅ Dashboard  
✅ 自助分析  
✅ Power BI / Sigma / Looker  

👉 **80% 分析型数仓都应该用 Star**  

---

## 5️⃣ Summary: Star Schema in Practice

> Star Schema 通过扁平化维度降低 Join 复杂度，是 BI 和自助分析最推荐的模型。

Here is a quick reference guide for building and justifying a Star Schema.
| Component | Key Action | Purpose |
| :--- | :--- | :--- |
| Fact Table | Define the Grain (e.g., "Order Line Item") | Ensures metrics are accurate and non-duplicated. |
| Fact Table | Store numeric Measures (Sales, Qty) | Data that can be summed/averaged. |
| Dimension | Store Descriptive Text (Name, Color, City) | Used for filtering and grouping (Slicing and Dicing). |
| Structure | Denormalize Dimensions | Reduces complexity and improves speed. |  

**In short:** You use a Star Schema because it is the **"Gold Standard"** for analytics. It sacrifices a bit of storage space (due to denormalization) to save you massive amounts of time in query performance and human understanding.    

---

# 三、Snowflake Schema（雪花模型）

## 1️⃣ What（是什么）

> **维度表进一步拆分成多级子维度表**

```
        Dim_Product
             |
       Dim_Category
             |
Dim_Date — Fact_Sales — Dim_Customer
```

---

## 2️⃣ How（怎么建）

### 示例

```
Dim_Product
- product_key
- product_name
- category_key

Dim_Category
- category_key
- category_name
- department
```

---

## 3️⃣ Why（为什么会出现）

| 目的    | 说明     |
| ----- | ------ |
| 减少冗余  | 规范化设计  |
| 维度复用  | 多事实表共享 |
| 主数据治理 | 统一层级   |

Why it is Good for Governance & Reuse
-   **Strict Data Integrity:** By splitting data into atomic tables (e.g., separating DimProduct, DimCategory, and DimSupplier), you eliminate data redundancy.
-   **Centralized Management:** If a value changes (e.g., a Supplier name is corrected), you only need to update it in one place, and it automatically reflects everywhere.
-   **Reusability:** A single DimDate table can be joined to multiple fact tables (Sales, Inventory, HR), ensuring everyone uses the exact same date logic.

Why it is Bad for Final BI Models
-   **Complex Joins:** To get a complete view of the data (e.g., "Show me Sales by Product Category"), the BI tool must perform multiple JOIN operations.
-   **Slow Query Performance:** In a data warehouse, JOIN operations on large datasets are computationally expensive and slow down report loading times significantly.
-   **Complexity for Users:** It is harder for analysts or BI tools to navigate a web of relationships compared to a single flat table.
---

## 4️⃣ Trade-off（代价）

❌ Join 变多  
❌ 查询复杂  
❌ BI 工具不友好  
❌ 性能不稳定  

---

## 5️⃣ When（适用场景）

✅ 主数据层（MDM）  
✅ 上游模型（Silver）  
✅ 存储成本敏感  
❌ **不推荐直接给 BI 用**  

Scenario Details
-   **Governance Scenario:** An **ETL/ELT Developer** or **Data Engineer** is building the raw data layer. They use a Snowflake Schema to clean the data, ensure no duplicates exist, and save storage space before pushing it to the analytics layer.
-   **BI Scenario:** A **Business Analyst** is creating a dashboard in Power BI/Tableau. They need the data to load instantly. A Snowflake Schema would cause the dashboard to lag; a Star Schema (denormalized) is preferred here.  

---

## 6️⃣ Quick Summary

> Snowflake Schema 更适合维度治理与复用，但不适合作为最终 BI 模型。


---

# 四、Star vs Snowflake 一眼对比表

| 对比项    | Star            | Snowflake    |
| ------ | --------------- | ------------ |
| 复杂度    | 低               | 高            |
| Join 数 | 少               | 多            |
| 性能     | 高               | 较低           |
| BI 友好度 | ⭐⭐⭐⭐⭐           | ⭐⭐           |
| 维护成本   | 低               | 高            |
| 推荐层级   | Gold / Semantic | Silver / MDM |

| Feature (特点) | Snowflake Schema (雪花模型) | Star Schema (星型模型) |
| :--- | :--- | :--- |
| Structure (结构) | Normalized (Normalized) - Many Tables | Denormalized (非规范化) - Fewer, Wider Tables |
| Storage (存储) | Efficient (Saves Space) | Redundant (Uses More Space) |
| Query Speed (查询速度) | Slower (Many Joins) | Faster (Fewer Joins) |
| Best For (最适合) | Data Staging / Governance | Final BI / Reporting |   
 
---

# 五、常见补充模型

---

## 1️⃣ 宽表（One Big Table）

### What

* 事实 + 维度全部拍平

### 优点

* 查询最快
* 简单

### 缺点

* 冗余严重
* 难维护
* 指标容易乱

### When

* 指定报表
* 高性能场景
* Feature Store

A **Feature Store** is essentially a specialized system designed to manage the lifecycle of features (data used for machine learning). While it often uses **Wide Tables** (Denormalized data) under the hood for efficiency, its use cases are more specific than general reporting.  
📦 What is a Feature Store? (The "Why")

Think of a Feature Store as a **"Middleman" between Data Engineers and Data Scientists**.

Its primary job is to ensure **Consistency**. It makes sure that the data used to *train* a model (yesterday) is calculated in *exactly* the same way as the data used to *predict* results (today/real-time).  

🎯 Feature Store Scenarios: "When" to Use It

Feature Stores are typically used in scenarios involving **Machine Learning (ML)** and **Artificial Intelligence (AI)**.   
Here are the most common scenarios with samples:  

1. Recommendation Systems (The Classic Use Case)  
This is where Feature Stores shine. You need to know *who the user is* (User Features) and *what the item is* (Item Features) to make a match.  

*   **Scenario:** "Customers who bought this also bought..."
*   **The Problem:** You have user behavior logs (clicks, views) in real-time, but user demographics (age, city) in a data warehouse. You need to combine them instantly.
*   **Feature Store Role:**
    *   **Denormalization:** It joins the "User Dimension" (age, city) with "User Facts" (last 30 min clicks) into one wide record.
    *   **Real-time:** When a user visits a page, the Feature Store serves the latest "User Click History" instantly to the recommendation algorithm.

2. Real-time Fraud Detection /风控 (Risk Control)  
This requires immediate decisions based on the latest activity.  

*   **Scenario:** A bank needs to decide in milliseconds whether to block a credit card transaction.
*   **The Problem:** The model needs to know if this transaction is unusual *right now*. It can't wait for a nightly batch job.
*   **Feature Store Role:**
    *   **Freshness:** It provides real-time features like "Number of transactions in the last 5 minutes" or "Total amount spent today."
    *   **Consistency:** It guarantees that the "Average Transaction Amount" used in training is calculated the same way as when the card is swiped in the store.

3. Search Engine Ranking (Personalization)  
Making search results relevant to the individual user.  

*   **Scenario:** You search for "jackets" on an e-commerce site.
*   **The Problem:** The system shouldn't just show popular jackets; it should show jackets based on your past browsing history and price range preferences.
*   **Feature Store Role:**
    *   **On-Demand Features:** It calculates a "Personalized Similarity Score" between the user's profile (stored as a wide table of interests) and the search query at the moment of search.

4. User Growth & Marketing (Lookalike Modeling)  
Finding new customers who behave like your best existing customers.  

*   **Scenario:** A marketing team wants to run an ad campaign targeting "High Value Users."
*   **The Problem:** Defining a "High Value User" requires complex calculations (e.g., RFM: Recency, Frequency, Monetary) that take time to compute.
*   **Feature Store Role:**
    *   **Pre-computation:** It pre-calculates complex metrics (like "Lifetime Value - LTV") and stores them as features.
    *   **Sharing:** It allows the Data Science team to build the LTV model once, and the Marketing team can directly use this feature without rebuilding the logic.

---

# 六、语义层建模

🧠 什么是语义层建模 (Semantic Layer Modeling)?

Think of the Semantic Layer as the **"Translator"** or **"Business Logic Engine"** sitting between the raw database (Physical Layer) and the end-user (Business User).  

While the **Physical Layer** (e.g., your Star Schema in a Data Warehouse) answers *"Where is the data stored?"*, the **Semantic Layer** answers:
*   *"What does this column mean in business terms?"*
*   *"How do we calculate 'Revenue' vs 'Profit'?"*
*   *"Can this user see data for the US only, or also for Europe?"*


### Power BI / Sigma 本质做什么？(What is the Essence?)  

> **在物理模型之上，定义业务语义**
When you build a model in Power BI or Sigma, you are essentially creating a **Semantic Model** (formerly called a Data Set in Power BI).  

**What it does:**
It takes the complex, technical SQL tables (your Star Schema) and **reshapes them into a business-friendly framework**. It tells the software:
1.  **How tables are related** (e.g., Orders belong to Customers).
2.  **How to calculate complex numbers** without writing SQL every time (e.g., Year-over-Year Growth).
3.  **How to organize data** for easy navigation (e.g., putting "Year," "Quarter," and "Month" into a hierarchy).

**In simple terms:** It turns a database full of cryptic field names (CUST_ID, SALES_AMT) into a self-service menu where users see "Customer Name" and "Sales Amount" and can just drag and drop to build reports.  

🏗️ 核心组成要素 (Key Components)  
包括：

* 指标定义
* 维度层级
* 业务口径
* 权限（RLS）

1. 指标定义 (Metrics & Calculations)  
This is where you define **"The Rules of Math."**
*   **Physical Layer:** Just has raw numbers (e.g., Price, Quantity).
*   **Semantic Layer:** Defines Revenue = Price * Quantity.
*   **Tools:** In Power BI, this is done using **DAX (Data Analysis Expressions)**. In Sigma, it's using Formula Language. This ensures that no matter who builds a report, "Revenue" is always calculated the same way (ensuring **consistency**).

2. 维度层级 (Hierarchies & Levels)  
This defines **"The Drill-Down Path."**
*   **Physical Layer:** Might have separate columns: Year, Month, Day.
*   **Semantic Layer:** Groups them into a hierarchy called Date where you can naturally drill from Year -> Quarter -> Month -> Day without the user having to manually select each field.

3. 业务口径 (Business Logic & Formatting)  
This is **"The Presentation Layer."**
*   **Aliases:** Changing technical field names (PROD_CD) to business names (Product Code).
*   **Formatting:** Ensuring that a number is displayed as currency ($), a percentage (%), or with the correct number of decimal places.
*   **Hidden Fields:** Hiding technical keys or intermediate calculation fields that business users don't need to see.

4. 权限 (Row-Level Security - RLS)  
This is **"The Gatekeeper."**
*   **Physical Layer:** Usually stores all data for everyone.
*   **Semantic Layer:** Applies filters based on who is logged in.
*   **Example:** A salesperson in the "West" region only sees data where Region = "West". This is configured directly in the semantic model (e.g., Power BI roles).


### 最佳实践：物理层 Star，语义层 业务模型   
This is the **Gold Standard Architecture** for modern analytics.  

1. 物理层 (Physical Layer) = Star Schema  
*   **Goal:** **Efficiency & Storage.**
*   **Structure:** Optimized for database performance. You have your Fact tables (big, skinny) and Dimension tables (small, wide) connected by keys.
*   **Location:** This lives in your Data Warehouse (e.g., Snowflake, BigQuery, Redshift) or Data Lake.

2. 语义层 (Semantic Layer) = Business Model  
*   **Goal:** **Usability & Governance.**
*   **Structure:** You import that Star Schema into Power BI/Sigma, and then you "flatten" or "model" it for the user.
    *   You might create **Calculated Tables** or **Measures**.
    *   You define the relationships (Even if the warehouse has a Snowflake schema, the semantic layer often denormalizes it into a Star for the user).
*   **Location:** This lives in your BI tool (Power BI Service, Sigma) or a standalone Semantic Layer tool.

📌 Summary 
>By separating these concerns, you get the best of both worlds: **fast queries** from the optimized physical layer and **easy, secure reporting** from the semantic layer.  

---

# 七、落地建议

## Power BI / Sigma 最佳组合

```
Snowflake / Lakehouse
   ↓
Snowflake Schema (Silver)
   ↓
Star Schema (Gold)
   ↓
Semantic Layer
   ↓
Self-service BI
```

---

# 八、Key Notes

> **事实定粒度，维度讲故事  
> BI 用 Star Schema，治理用 Snowflake Schema  
> 物理管性能，语义管口径**  

---

# 九、总结

> 在分析建模中，Star Schema 是最主流的 BI 模型，强调简单 Join 和高性能查询；  
> Snowflake Schema 更偏向维度规范化与主数据治理，适合上游层而非最终消费层；  
> 实际生产中通常采用 Snowflake Schema在中间层治理维度，而在 Gold / 语义层提供 Star Schema 供 BI 使用。  

---
