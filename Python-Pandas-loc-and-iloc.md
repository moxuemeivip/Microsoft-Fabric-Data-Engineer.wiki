**loc** and **iloc** in pandas,both support selecting rows and columns, slicing, boolean filtering, and assignment.
* .loc → Label-based selection
> Use row/column labels (index/column names).  
> Slices are inclusive of the end label.


* .iloc → Position-based selection
> Use integer positions (0…n-1).  
> Slices are end-exclusive like standard Python slicing.

```Python
import pandas as pd

df = pd.DataFrame(
    {
        "city":   ["Shanghai", "Beijing", "Shenzhen", "Hangzhou", "Chengdu"],
        "sales":  [120, 90, 75, 60, 110],
        "growth": [0.12, 0.08, -0.01, 0.05, 0.10],
    },
    index=["A100", "B200", "C300", "D400", "E500"]
)
df
```
<img width="332" height="233" alt="image" src="https://github.com/user-attachments/assets/2608c4b5-3201-40ed-b9f5-05df550457d1" /><br>

Basic Selection -->.loc (by label)  
```Python
# Single row by index label
result = df.loc["B200"]
print(result)

# Row(s) and column(s) by labels
result = df.loc["D400", "sales"]
print(result)
```
<img width="239" height="125" alt="image" src="https://github.com/user-attachments/assets/e0530cf7-24da-48e6-a6d6-0e3f51027b47" /><br>
<img width="214" height="170" alt="image" src="https://github.com/user-attachments/assets/f34f1c80-774b-40a6-80ea-fad14938bbbe" /><br>

Basic Selection -->.iloc (by position)  
```Python
# Single row by position (1st index = 0)
result = df.iloc[0]
print(result)

# Row(s) and column(s) by positions
result = df.iloc[3, 2]
print(result)
result = df.iloc[[1,2, 4], [0, 2]]
print(result)
```
<img width="217" height="214" alt="image" src="https://github.com/user-attachments/assets/4a794933-d46a-4bda-b2b8-657923e3857c" /><br>
<img width="214" height="168" alt="image" src="https://github.com/user-attachments/assets/c2e82473-c923-4d56-81de-503dde264e26" /><br>

**Slicing Semantics**

```Python
#.loc slices are inclusive of the stop label
# Includes both "B200" and "D400"; includes columns from "sales" through "growth"
locResult = df.loc["B200":"D400", "sales":"growth"]
print("locResult:")
print(locResult)

#.iloc slices are end-exclusive
# Rows 1 up to (but not including) 4; columns 1 up to (but not including) 3
ilocResult = df.iloc[1:4, 1:3]
print("ilocResult:")
print(ilocResult)
```
<img width="175" height="216" alt="image" src="https://github.com/user-attachments/assets/42af1050-6b33-4743-9715-a25fcfe0a486" /><br>
<img width="211" height="165" alt="image" src="https://github.com/user-attachments/assets/af1b32a2-5c01-45c5-b62f-055c0368e43a" /><br>


```Python
#Boolean Filtering
#With .loc (label-aligned)
#If you pass a boolean Series with an index, .loc will align by labels:
mask = df["sales"] >= 100
print(".loc:")
print(mask)

#A boolean Series with different index can still work with .loc because it aligns by labels:
m = pd.Series([True, False, True], index=["A100", "C300", "E500"])
print(m)
#This aligns m with df.index and safely selects rows where the label exists and m is True
mask = m.reindex(df.index, fill_value=False)
print(mask)

result = df.loc[mask, "sales"]  # selects A100, C300, E500 by label; missing labels treated as False
print(result)
```
<img width="356" height="475" alt="image" src="https://github.com/user-attachments/assets/b5714e75-6f77-4c21-be01-0b4adccbac3b" /><br>


```Python
#With .iloc (position-aligned)
#Boolean indexer must be array-like of same length and is used by position:
pos_mask = pd.Series([True, False, True, False, True])
print("pos_mask:")
print(pos_mask)


# Boolean filtering using .iloc
result = df.iloc[pos_mask.to_numpy()]  # or simply df.iloc[pos_mask]
print(".iloc rows:")
print(result)

result = df.iloc[pos_mask.to_numpy(),[0,1]]  # or simply df.iloc[pos_mask]
print("Boolean filtering .iloc rows with city and sales:")
print(result)
```
<img width="413" height="356" alt="image" src="https://github.com/user-attachments/assets/b12325a6-5c89-461f-961b-b8a19d7fa3dc" /><br>


<img width="214" height="167" alt="image" src="https://github.com/user-attachments/assets/83387523-461f-4acc-9529-29380f1a1a18" /><br>

```Python
#Setting Values (assignment)
#Both allow safe, single-call assignment (avoid chained indexing)

# Set a single cell by label
df.loc["C300", "growth"] = 0.02

# Set first two rows' 'sales' to 0 by position
df.iloc[:2, df.columns.get_loc("sales")] = 0
df
```
<img width="222" height="175" alt="image" src="https://github.com/user-attachments/assets/0cd70884-bd6e-40b9-a5a4-3b3bcc9a368b" /><br>
<img width="357" height="439" alt="image" src="https://github.com/user-attachments/assets/71691cc4-45a0-4b8b-97b0-b1aa873cb2f0" /><br>
<img width="306" height="246" alt="image" src="https://github.com/user-attachments/assets/55bcf02e-5591-44cd-bf13-8722813a9872" /><br>

Quick Cheat Sheet  


Use .loc when:  

* You’re selecting by index/column labels.
* You want inclusive slicing ("start_label":"end_label").
* You need alignment by labels (e.g., boolean masks keyed by IDs).
* You’re updating data by conditions or names.



Use .iloc when:  

* You’re selecting by integer positions.
* You want Python-style end-exclusive slicing.
* You need negative indexing (e.g., last row/column).
* You’re doing positional feature slicing for modeling.

