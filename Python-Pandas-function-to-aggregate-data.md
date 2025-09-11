In **Pandas**, the primary function used to aggregate data is **`groupby()`**, often combined with aggregation functions like `sum()`, `mean()`, `count()`, `min()`, `max()`, etc.

---

### 🔧 Basic Syntax

```python
df.groupby('column_name').agg({'another_column': 'aggregation_function'})
```

Or more simply:

```python
df.groupby('column_name')['another_column'].mean()
```

---

### 📘 Sample Scenarios

#### **Scenario 1: Sales Data Aggregation**

```python
import pandas as pd

# Sample data
data = {
    'Region': ['East', 'West', 'East', 'West', 'East'],
    'Sales': [100, 200, 150, 300, 120]
}
df = pd.DataFrame(data)

# Aggregate total sales by region
result = df.groupby('Region')['Sales'].sum()
print(result)
```

**Output:**
```
Region
East    370
West    500
Name: Sales, dtype: int64
```

---

#### **Scenario 2: Multiple Aggregations**

```python
# Aggregate both sum and mean of sales by region
result = df.groupby('Region')['Sales'].agg(['sum', 'mean'])
print(result)
```

**Output:**
```
        sum   mean
Region             
East     370  123.33
West     500  250.00
```

---

#### **Scenario 3: Aggregating Multiple Columns**

```python
data = {
    'Department': ['IT', 'HR', 'IT', 'HR', 'Finance'],
    'Salary': [70000, 50000, 80000, 52000, 60000],
    'Bonus': [5000, 3000, 6000, 3200, 4000]
}
df = pd.DataFrame(data)

# Aggregate salary and bonus by department
result = df.groupby('Department').agg({
    'Salary': 'mean',
    'Bonus': 'sum'
})
print(result)
```

```python
import pandas as pd

# Sample data
data = {
    'Region': ['East', 'West', 'East', 'West', 'East'],
    'Sales': [100, 200, 150, 300, 120]
}
#print(data)

df = pd.DataFrame(data)

# Aggregate total sales by region
result = df.groupby('Region')['Sales'].sum()
print(result)

result = df.groupby('Region')['Sales'].agg(['sum'])
print(result)

# Aggregate both sum and mean of sales by region
resultMultiple = df.groupby('Region')['Sales'].agg(['sum', 'mean','count','min','max'])
print(resultMultiple)
```
<img width="423" height="305" alt="image" src="https://github.com/user-attachments/assets/f0884f35-c326-48ec-b47d-89508f3de5b7" />


```python
import pandas as pd

# Sample data
data = {
    'Team': ['A', 'A', 'B', 'B', 'C'],
    'Score': [10, 20, 15, 25, 30]
}
df = pd.DataFrame(data)

# Multiple conditional aggregations
result = df.groupby('Team').agg({
    'Score': [
        ('Sum_Below_25', lambda x: x[x < 25].sum()),
        ('Count_Below_25', lambda x: (x < 25).sum()),
        ('Avg_Below_25', lambda x: x[x < 25].mean())
    ]
})

print(result)
```
<img width="428" height="168" alt="image" src="https://github.com/user-attachments/assets/d8cf010b-97b7-4f9f-9a85-ef1ee72616c0" />


***
Here are some useful **Pandas aggregation examples for categorical data**, which typically involves grouping and summarizing based on non-numeric columns like categories, labels, or strings.

---

### 📘 Example 1: Count Occurrences of Each Category

```python
import pandas as pd

data = {
    'Department': ['HR', 'IT', 'HR', 'Finance', 'IT', 'Finance', 'HR'],
    'Employee': ['Alice', 'Bob', 'Charlie', 'David', 'Eve', 'Frank', 'Grace']
}
df = pd.DataFrame(data)

# Count number of employees per department
result = df.groupby('Department')['Employee'].count()
print(result)
```

---

### 📘 Example 2: Most Frequent Category per Group

```python
data = {
    'Team': ['A', 'A', 'B', 'B', 'C', 'C', 'C'],
    'Role': ['Dev', 'Dev', 'QA', 'Dev', 'QA', 'QA', 'Dev']
}
df = pd.DataFrame(data)

# Most common role per team
result = df.groupby('Team')['Role'].agg(lambda x: x.mode()[0])
print(result)
```

---

### 📘 Example 3: Unique Categories per Group

```python
# List unique roles per team
result = df.groupby('Team')['Role'].agg(lambda x: list(set(x)))
print(result)
```

---

### 📘 Example 4: Aggregating with Multiple Categorical Columns

```python
data = {
    'Region': ['East', 'East', 'West', 'West', 'East'],
    'Product': ['A', 'B', 'A', 'B', 'A'],
    'Sales': [100, 150, 200, 250, 120]
}
df = pd.DataFrame(data)

# Total sales per region and product
result = df.groupby(['Region', 'Product'])['Sales'].sum().unstack()
print(result)
```

---
Here are some useful **Pandas aggregation examples for categorical data**, which typically involves grouping and summarizing based on non-numeric columns like categories, labels, or strings.

---

### 📘 Example 1: Count Occurrences of Each Category

```python
import pandas as pd

data = {
    'Department': ['HR', 'IT', 'HR', 'Finance', 'IT', 'Finance', 'HR'],
    'Employee': ['Alice', 'Bob', 'Charlie', 'David', 'Eve', 'Frank', 'Grace']
}
df = pd.DataFrame(data)

# Count number of employees per department
result = df.groupby('Department')['Employee'].count()
print(result)
```

---

### 📘 Example 2: Most Frequent Category per Group

```python
data = {
    'Team': ['A', 'A', 'B', 'B', 'C', 'C', 'C'],
    'Role': ['Dev', 'Dev', 'QA', 'Dev', 'QA', 'QA', 'Dev']
}
df = pd.DataFrame(data)

# Most common role per team
result = df.groupby('Team')['Role'].agg(lambda x: x.mode()[0])
print(result)
```

---

### 📘 Example 3: Unique Categories per Group

```python
# List unique roles per team
result = df.groupby('Team')['Role'].agg(lambda x: list(set(x)))
print(result)
```

---

### 📘 Example 4: Aggregating with Multiple Categorical Columns

```python
data = {
    'Region': ['East', 'East', 'West', 'West', 'East'],
    'Product': ['A', 'B', 'A', 'B', 'A'],
    'Sales': [100, 150, 200, 250, 120]
}
df = pd.DataFrame(data)

# Total sales per region and product
result = df.groupby(['Region', 'Product'])['Sales'].sum().unstack()
print(result)
```

---
Count Occurrences of Each Category

```python
import pandas as pd

data = {
    'Department': ['HR', 'IT', 'HR', 'Finance', 'IT', 'Finance', 'HR'],
    'Employee': ['Alice', 'Bob', 'Charlie', 'David', 'Eve', 'Frank', 'Grace']
}
df = pd.DataFrame(data)

# Count number of employees per department
result = df.groupby('Department')['Employee'].count()
print(result)
```
<img width="304" height="183" alt="image" src="https://github.com/user-attachments/assets/39e73bc5-9813-47e2-a536-f39ec555da74" />

Most Frequent Category per Group

```python
data = {
    'Team': ['A', 'A', 'B', 'B', 'C', 'C', 'C'],
    'Role': ['Dev', 'Dev', 'QA', 'Dev', 'QA', 'QA', 'Dev']
}
df = pd.DataFrame(data)

# Most common role per team
result = df.groupby('Team')['Role'].agg(lambda x: x.mode())
print(result)

result = df.groupby('Team')['Role'].agg(lambda x: x.mode()[0])
print(result)
```
<img width="308" height="259" alt="image" src="https://github.com/user-attachments/assets/67865585-156e-46ae-b0e2-c0dc091cdc78" />

Grouped by Team:
* Team A: ['Dev', 'Dev'] → Mode: 'Dev'
* Team B: ['QA', 'Dev'] → Mode: 'Dev' and 'QA' (tie) → [0] returns 'Dev'
* Team C: ['QA', 'QA', 'Dev'] → Mode: 'QA'

Unique Categories per Group

```python
# List unique roles per team
result = df.groupby('Team')['Role'].agg(lambda x: list(set(x)))
print(result)
```
<img width="250" height="143" alt="image" src="https://github.com/user-attachments/assets/edc350b9-c987-4b2c-ad94-4810f2822068" />

Aggregating with Multiple Categorical Columns

```python
data = {
    'Region': ['East', 'East', 'West', 'West', 'East'],
    'Product': ['A', 'B', 'A', 'B', 'A'],
    'Sales': [100, 150, 200, 250, 120]
}
df = pd.DataFrame(data)

# 1️⃣ Grouped sum (multi-index Series)
result = df.groupby(['Region', 'Product'])['Sales'].sum()
print(result)

# 2️⃣ Unstacked result (pivot-style DataFrame)
resultunstack = df.groupby(['Region', 'Product'])['Sales'].sum().unstack()
print(resultunstack)
```
<img width="268" height="248" alt="image" src="https://github.com/user-attachments/assets/010e3b91-c04a-456c-9d50-f60f02c3bef9" /><br>  
<img width="470" height="443" alt="image" src="https://github.com/user-attachments/assets/2e6cdcb6-5892-4bb3-93e8-22a8932cd427" /><br>   
<img width="457" height="483" alt="image" src="https://github.com/user-attachments/assets/ab36201f-1791-4e51-9cd3-6e03db4f6d14" /><br>  

<img width="614" height="274" alt="image" src="https://github.com/user-attachments/assets/a3f51cf3-45b9-4761-a6cd-be6630139b38" /><br>  





