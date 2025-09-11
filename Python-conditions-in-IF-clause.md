In Python, an if clause evaluates an expression and decides whether to execute a block based on the expression’s truth value.

Truthiness: What counts as “True” or “False”  
Python doesn’t require a literal True/False—it uses truthiness.
* Falsy values: False, None, 0 (all numeric zeros: 0, 0.0, 0j), '' (empty string), [], {}, (), set(), range(0), and any object with __bool__ returning False or __len__ equal to 0.
* Truthy values: Everything else.

```Python
values = [0, "", [], None, [1], "hi", 42]
for v in values:
    if v:
        print(f"{v!r} is Truthy")
    else:
        print(f"{v!r} is Falsy")

```  
<img width="247" height="195" alt="image" src="https://github.com/user-attachments/assets/5ab60f0f-8d70-434c-b101-df6b7a9c4c99" /><br>

and, or, not: Evaluation & Short-Circuiting  
Python’s boolean operators short‑circuit, meaning they stop as soon as the result is determined—and they return one of the operands, not necessarily a bool.  
* A and B: evaluate A. If A is falsy, return A. Else evaluate and return B.
* A or B: evaluate A. If A is truthy, return A. Else return B.
* not A: always returns True or False.

```Python
def expensive():
    print("called")
    return True

flag = False
result = flag and expensive()   # expensive() is NOT called (short-circuit)
print(result)                   # False

print(0 or "fallback")          # "fallback"
print(10 and "ok")              # "ok" (not True)
print(not [])                   # True
```
<img width="178" height="118" alt="image" src="https://github.com/user-attachments/assets/986192f4-cfed-4224-adee-294e6550a58c" /><br>


```Python
score = 83
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"        # only this block runs
elif score >= 70:
    grade = "C"
else:
    grade = "D"

print(grade) # B
```

Network retries (short-circuit to avoid extra work)  

```Python
def should_retry(status, attempts):
    return status in {500, 502, 503, 504} and attempts < 3

attempts = 0
while True:
    status = call_api()
    if not should_retry(status, attempts):
        break
    attempts += 1

```
Pitfalls  

* Don’t use == None; use is None.
* and/or return operands, not strictly booleans; in arithmetic/concatenation that can surprise you.
* Operator precedence can be tricky: write if (a and b) or c: if in doubt.
* Avoid if x == True:—prefer if x:.
* Numpy/Pandas: if arr: or if df: raises errors because truth value is ambiguous.
* * Use if arr.size > 0 or if arr.any(); for pandas: if not df.empty.



Best Practices

* Keep conditions simple; extract to named functions/variables if long.
* Use chained comparisons: 0 < x < 1.
* Use guard clauses for early exits.
* Prefer membership checks (in) for clarity.
* Use any() / all() when checking multiple predicates

```Python
if all([x > 0, y > 0, z > 0]):
    ...
```
