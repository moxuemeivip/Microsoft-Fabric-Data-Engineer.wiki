# Python Counter类 详细讲解

## 1. Counter 基本概念

**Counter** 是 Python 标准库 `collections` 模块中的一个容器类，用于**快速统计可迭代对象中元素的出现频率**。它是 `dict` 类的子类，因此具有字典的所有特性，同时添加了额外的计数功能。

### 导入方式
```python
from collections import Counter
```

## 2. 支持的输入数据结构

Counter 可以接受任何**可哈希的可迭代对象**作为输入，主要包括：

| 数据结构 | 示例 | 说明 |
|---------|------|------|
| 字符串 | `Counter("hello")` | 统计每个字符的出现次数 |
| 列表 | `Counter([1, 2, 2, 3])` | 统计每个元素的出现次数 |
| 元组 | `Counter((1, 2, 2, 3))` | 统计每个元素的出现次数 |
| 集合 | `Counter({1, 2, 3})` | 集合中每个元素只出现一次 |
| 字典 | `Counter({"a": 2, "b": 3})` | 直接使用字典作为初始计数 |
| 生成器 | `Counter(x for x in range(5) for _ in range(x))` | 接受生成器表达式 |

### 示例：不同输入类型
```python
# 字符串
print(Counter("hello"))  # Counter({'l': 2, 'h': 1, 'e': 1, 'o': 1})

# 列表
print(Counter([1, 2, 2, 3, 3, 3]))  # Counter({3: 3, 2: 2, 1: 1})

# 元组
print(Counter(("apple", "banana", "apple", "orange")))  # Counter({'apple': 2, 'banana': 1, 'orange': 1})

# 字典
print(Counter({"a": 2, "b": 5, "c": 1}))  # Counter({'b': 5, 'a': 2, 'c': 1})
```

## 3. Counter 的遍历方式

Counter 作为字典的子类，支持所有字典的遍历方式：

### 3.1 遍历键（元素）
```python
c = Counter("hello")
for char in c:
    print(char)  # 输出: h, e, l, o
```

### 3.2 遍历值（计数）
```python
c = Counter("hello")
for count in c.values():
    print(count)  # 输出: 1, 1, 2, 1
```

### 3.3 遍历键值对
```python
c = Counter("hello")
for char, count in c.items():
    print(f"{char}: {count}")
# 输出:
# h: 1
# e: 1
# l: 2
# o: 1
```

### 3.4 遍历按计数排序的元素
```python
c = Counter("hello")
for char, count in c.most_common():
    print(f"{char}: {count}")
# 输出（按计数降序）:
# l: 2
# h: 1
# e: 1
# o: 1
```

## 4. Counter 支持的核心方法

### 4.1 most_common([n])
- **功能**：返回出现次数最多的 n 个元素
- **参数**：n（可选），要返回的元素数量
- **返回值**：列表，包含 (元素, 计数) 元组，按计数降序排列
- **示例**：
  ```python
  c = Counter([1, 2, 2, 3, 3, 3, 4, 4, 4, 4])
  print(c.most_common(2))  # [(4, 4), (3, 3)]
  print(c.most_common())   # [(4, 4), (3, 3), (2, 2), (1, 1)]
  ```

### 4.2 elements()
- **功能**：返回一个迭代器，包含所有元素（重复出现的元素会多次出现）
- **注意**：只返回计数大于0的元素
- **示例**：
  ```python
  c = Counter(a=3, b=1, c=0)
  print(list(c.elements()))  # ['a', 'a', 'a', 'b']
  ```

### 4.3 update([iterable-or-mapping])
- **功能**：更新计数（增加）
- **参数**：可迭代对象或字典
- **示例**：
  ```python
  c = Counter("hello")
  c.update("world")  # 添加新字符串
  print(c)  # Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, 'w': 1, 'r': 1, 'd': 1})
  
  c.update({"l": 2, "o": 1})  # 添加字典
  print(c)  # Counter({'l': 5, 'o': 3, 'h': 1, 'e': 1, 'w': 1, 'r': 1, 'd': 1})
  ```

### 4.4 subtract([iterable-or-mapping])
- **功能**：更新计数（减少）
- **参数**：可迭代对象或字典
- **注意**：计数可以变为负数
- **示例**：
  ```python
  c = Counter(a=3, b=2)
  c.subtract({"a": 1, "b": 3})
  print(c)  # Counter({'a': 2, 'b': -1})
  ```

### 4.5 total() (Python 3.10+)
- **功能**：返回所有元素的总计数
- **示例**：
  ```python
  c = Counter([1, 2, 2, 3, 3, 3])
  print(c.total())  # 9 (1+2+2+3+3+3)
  ```

### 4.6 字典方法
由于 Counter 是 dict 的子类，它继承了所有字典方法：
- `keys()`：返回所有元素
- `values()`：返回所有计数
- `items()`：返回 (元素, 计数) 对
- `get(key, default)`：获取指定元素的计数，不存在则返回默认值
- `pop(key)`：删除并返回指定元素的计数
- `clear()`：清空所有计数

## 5. Counter 的数学运算

Counter 支持多种数学运算，方便处理计数数据：

### 5.1 加法 (+)
合并两个 Counter，计数相加
```python
c1 = Counter(a=3, b=2)
c2 = Counter(a=1, b=4, c=2)
print(c1 + c2)  # Counter({'b': 6, 'a': 4, 'c': 2})
```

### 5.2 减法 (-)
计算两个 Counter 的差，只保留正计数
```python
c1 = Counter(a=3, b=2)
c2 = Counter(a=1, b=4, c=2)
print(c1 - c2)  # Counter({'a': 2})
```

### 5.3 交集 (&)
取两个 Counter 的交集，计数取最小值
```python
c1 = Counter(a=3, b=2)
c2 = Counter(a=1, b=4, c=2)
print(c1 & c2)  # Counter({'a': 1, 'b': 2})
```

### 5.4 并集 (|)
取两个 Counter 的并集，计数取最大值
```python
c1 = Counter(a=3, b=2)
c2 = Counter(a=1, b=4, c=2)
print(c1 | c2)  # Counter({'a': 3, 'b': 4, 'c': 2})
```

## 6. 使用注意事项

### 6.1 元素必须可哈希
- Counter 的元素必须是可哈希的（不可变类型）
- 列表、字典等可变类型不能作为 Counter 的元素
- 错误示例：`Counter([[1, 2], [1, 2]])` 会抛出 TypeError

### 6.2 零和负计数
- Counter 允许零和负计数
- `elements()` 方法会忽略零和负计数
- 示例：`Counter(a=-1, b=0, c=2).elements()` → `['c', 'c']`

### 6.3 与普通字典的区别
- Counter 提供了额外的计数方法和数学运算
- Counter 的 `most_common()` 方法便于获取高频元素
- Counter 的 `update()` 和 `subtract()` 方法支持批量更新

## 7. 常见应用场景

### 7.1 统计文本频率
```python
text = "Hello world! Hello everyone!"
word_counts = Counter(text.lower().split())
print(word_counts.most_common(3))  # [('hello', 2), ('world!', 1), ('everyone!', 1)]
```

### 7.2 找出唯一元素
```python
nums = [1, 2, 2, 3, 4, 4, 5]
unique_elements = [num for num, count in Counter(nums).items() if count == 1]
print(unique_elements)  # [1, 3, 5]
```

### 7.3 验证括号平衡
```python
def is_balanced(parentheses):
    counts = Counter(parentheses)
    return counts.get('(', 0) == counts.get(')', 0)

print(is_balanced("((()))"))  # True
print(is_balanced("(()"))     # False
```

### 7.4 数组交集
```python
def intersect(nums1, nums2):
    c1 = Counter(nums1)
    c2 = Counter(nums2)
    return list((c1 & c2).elements())

print(intersect([1, 2, 2, 1], [2, 2]))  # [2, 2]
```

## 8. 性能特点

- **时间复杂度**：
  - 创建 Counter：O(n)，n 是输入元素数量
  - most_common(k)：O(n log k)
  - elements()：O(n)
  - 数学运算：O(n)
- **空间复杂度**：O(k)，k 是不同元素的数量

Counter 是 Python 中处理计数问题的高效工具，掌握它可以极大提高数据统计和分析的效率。