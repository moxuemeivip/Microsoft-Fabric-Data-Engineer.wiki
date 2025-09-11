In Python, lists and tuples are both ordered collections, but they’re designed for different purposes. 

List ([]): Mutable, dynamic, lots of methods → best for collections that change over time.

Tuple (()): Immutable, hashable (if contents are hashable), slightly lighter/faster → best for fixed records and safe, read-only data.

**Key Differences**

<img width="629" height="354" alt="image" src="https://github.com/user-attachments/assets/6c06d641-5ccf-44a7-bbbf-970544f026f5" />

Creating and mutating

```Python
# List (mutable)
nums = [1, 2, 3]
nums.append(4)       # [1, 2, 3, 4]
nums[0] = 10        # [10, 2, 3, 4]

# Tuple (immutable)
point = (1, 2, 3)
# point[0] = 10      # ❌ TypeError: 'tuple' object does not support item assignment

```

Tuples as dictionary keys (hashable)

```Python
# Good for coordinates, composite keys, cache keys
cache = {}
key = ('GET', '/api/items', 200)
cache[key] = {'count': 42}
```

```Python
from pprint import pprint

# Our cache (dict) where the key is a tuple: (method, path, status)
cache = {}

def remember(method, path, status, payload):
    key = (method, path, status)
    cache[key] = payload

# Store a few entries
remember('GET',  '/api/items', 200, {'count': 42})
remember('GET',  '/api/items', 404, {'error': 'Not Found'})
remember('POST', '/api/items', 201, {'id': 123})

# 1) Fetch and print a single value by its composite key
print(cache[('GET', '/api/items', 200)])  # -> {'count': 42}

# 2) Safe fetch with a default (returns 'not cached' if key is missing)
print(cache.get(('GET', '/api/items', 500), 'not cached'))  # -> 'not cached'

# 3) Print ONLY the values as a list
print(list(cache.values()))
# Example output: [{'count': 42}, {'error': 'Not Found'}, {'id': 123}]

# 4) Print keys and values in a readable format
for (method, path, status), value in cache.items():
    print(f'{method} {path} -> {status}: {value}')

# 5) Pretty-print the entire dictionary (shows keys and values)
pprint(cache)
```
<img width="642" height="260" alt="image" src="https://github.com/user-attachments/assets/2a44b8f3-f9c9-43ba-bf70-bb70cb231481" />

Returning multiple values (common Python idiom)

```Python
def min_max(values):
    return min(values), max(values)  # returns a tuple

lo, hi = min_max([3, 1, 8, 2])      # tuple unpacking
# lo == 1, hi == 8

print(lo, hi)
print(f'lo == {lo},hi == {hi}')
print(min_max([3, 1, 8, 2]))
```
<img width="190" height="113" alt="image" src="https://github.com/user-attachments/assets/7b4270a6-e691-486f-8cd7-933cfee4e4bd" />

Packing & unpacking

```Python
# Packing
record = 'Lulu', 'Shanghai', 'Engineer'   # tuple without parentheses

# Unpacking
name, city, role = record

print(name, city, role)
print(f'name={name}, city={city}, role={role}')

# Star-unpacking
head, *middle, tail = [1, 2, 3, 4, 5]  # head=1, middle=[2,3,4], tail=5

print(f'head={head}')
print(f'middle={middle}')
print(f'tail={tail}')
```
<img width="537" height="147" alt="image" src="https://github.com/user-attachments/assets/a3ffe3ba-0726-4a77-bdcc-03e565929ea7" />

Single-element tuple gotcha

```Python
x = (1)     # This is just the integer 1
y = (1,)    # ✅ This is a tuple with one element

print(x)
print(y)
```
<img width="192" height="87" alt="image" src="https://github.com/user-attachments/assets/fabbc256-14c8-4e2e-bc8f-f41d325ac24a" />

“Immutable container” ≠ “immutable contents”

```Python
t = ([], 2, 3)
t[0].append('changed')    # This works: the list inside the tuple is still mutable
t[0].append('by') 
t[0].append('Lulu') 
print(t)
```
<img width="408" height="64" alt="image" src="https://github.com/user-attachments/assets/a65bdc7f-7207-41be-a1c8-ea9996e8e50a" />

Converting between them

```Python
lst = [1, 2, 3]
tpl = tuple(lst)          # (1, 2, 3)
lst2 = list(tpl)         # [1, 2, 3]
print(lst)
print(tpl)
print(lst2)
```
<img width="303" height="102" alt="image" src="https://github.com/user-attachments/assets/d9a5e15f-1ff6-4619-bc50-d702553d7522" />

```Python
#When to Use Which (Practical Scenarios)

#1.Fixed records / structured data → Tuple
#Example: a database row, a 2D/3D coordinate, RGB color, feature vector.
user = ('lulu', 'Shanghai', 'Sr Tech Eng')
print(user) #-->('lulu', 'Shanghai', 'Sr Tech Eng')

#2.Named records → collections.namedtuple
from collections import namedtuple
UserNamed = namedtuple('User', 'name city role')
u = UserNamed('Lulu', 'Shanghai', 'Sr Tech Eng')
print(u)  #-->User(name='Lulu', city='Shanghai', role='Sr Tech Eng')

#3.Safe, read-only configuration or constants → Tuple
ALLOWED_STATUSES = ('open', 'in_progress', 'closed')
print(ALLOWED_STATUSES) #-->('open', 'in_progress', 'closed')

#4.Keys in dict or elements in set → Tuple
#Composite keys for caching/lookups.
seen = set()
seen.add(('user123', '2025-09-11'))
print(seen) #-->{('user123', '2025-09-11')}

#5.Dynamic collections that grow/shrink → List
#Queues, stacks, accumulating results, building payloads.
tasks = []
tasks.append('restart_service')
tasks.append('have_a_retry')
print(tasks) #-->['restart_service', 'have_a_retry']

#6.Sorting/mutation-heavy operations → List
#Sorting in place, filtering with removal, batching, etc.
nums = [5, 3, 9]
nums.sort()
print(nums) #-->[3, 5, 9]
```
<img width="481" height="165" alt="image" src="https://github.com/user-attachments/assets/71b149ae-c4cb-4cc8-8a5c-e59246ea9561" />

<img width="1252" height="324" alt="image" src="https://github.com/user-attachments/assets/1054e449-f2cb-4747-a48a-fc8c5bbf1337" />


```Python
#Quick look at memory/speed 

import sys, timeit

print(sys.getsizeof([1, 2, 3]))     # list size
print(sys.getsizeof((1, 2, 3)))     # tuple size (usually smaller)

print(timeit.timeit('x=(1,2,3,4,5)', number=10_000_000))  # tuple creation
print(timeit.timeit('x=[1,2,3,4,5]', number=10_000_000))  # list creation
```
<img width="315" height="120" alt="image" src="https://github.com/user-attachments/assets/6feaf919-2d59-4a3e-828b-7de201c09fd3" />

