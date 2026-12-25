# Python 推导式（Comprehensions）

## 目录

1. List Comprehension（列表推导式）
2. List Comprehension + if（筛选）
3. 同时筛选和转换
4. List Comprehension + if-else（条件转换）
5. 处理字符串
6. 处理 Dictionary
7. Set Comprehension（集合推导式）
8. Dictionary Comprehension（字典推导式）
9. 三种推导式的区别
10. Generator Expression（生成器表达式）
11. 常见错误
12. 学习重点总结

---

## 1. List Comprehension（列表推导式）

List Comprehension 可以用更简洁的语法创建新的 List。

**基本语法：**

```python
[expression for item in iterable]
```

- `expression`：决定放入新 List 的内容。
- `for`：逐个取出元素。
- `in`：指定数据来源。

### 普通写法

```python
squares = []

for number in range(1, 6):
    squares.append(number * number)

print(squares)
```

### List Comprehension 写法

```python
squares = [number * number for number in range(1, 6)]

print(squares)
```

输出：

```text
[1, 4, 9, 16, 25]
```

两种写法的结果相同，但 List Comprehension 更简洁。

---

## 2. List Comprehension + if：筛选元素

使用 `if` 可以筛选符合条件的元素。

**语法：**

```python
[expression for item in iterable if condition]
```

只有符合条件的元素才会加入新 List。

### 示例 1：只保留偶数

```python
numbers = [3, 8, 11, 14, 17, 20]

even_numbers = [
    number for number in numbers
    if number % 2 == 0
]

print(even_numbers)
```

输出：

```text
[8, 14, 20]
```

### 示例 2：只保留大于 10 的数字

```python
large_numbers = [
    number for number in numbers
    if number > 10
]

print(large_numbers)
```

输出：

```text
[11, 14, 17, 20]
```

---

## 3. 同时筛选和转换

List Comprehension 不仅可以筛选元素，也可以同时修改元素的值。

### 示例 1：筛选偶数并计算平方

```python
numbers = [2, 3, 4, 5, 6, 7]

even_squares = [
    number ** 2 for number in numbers
    if number % 2 == 0
]

print(even_squares)
```

输出：

```text
[4, 16, 36]
```

### 示例 2：筛选大于 5 的数字，再乘以 3

```python
tripled = [
    number * 3 for number in numbers
    if number > 5
]

print(tripled)
```

输出：

```text
[18, 21]
```

执行顺序：

1. 从原本的 List 取出数字。
2. 判断 `if` 条件。
3. 符合条件才执行表达式。
4. 将结果放入新 List。

---

## 4. List Comprehension + if-else：条件转换

`if-else` 可以根据条件决定每个元素转换成什么。

**语法：**

```python
[value_if_true if condition else value_if_false
 for item in iterable]
```

注意：这里的 `if-else` 是转换，不是筛选。

每个元素都会产生一个结果。

### 示例

```python
numbers = [1, 2, 3, 4, 5]

size_labels = [
    "Big" if number >= 3 else "Small"
    for number in numbers
]

print(size_labels)
```

输出：

```text
['Small', 'Small', 'Big', 'Big', 'Big']
```

### 两种 if 的区别

**筛选：**

```python
[x for x in numbers if x >= 3]
```

只保留符合条件的元素。

**条件转换：**

```python
["Big" if x >= 3 else "Small" for x in numbers]
```

所有元素都会保留，但转换成不同结果。

---

## 5. 处理字符串

List Comprehension 也可以处理字符串。

常用方法：

| 方法 | 用途 |
|---|---|
| `upper()` | 转换成大写 |
| `lower()` | 转换成小写 |
| `len()` | 取得字符串长度 |

### 示例：筛选长度大于 4 的名字，并转换成大写

```python
names = ["alice", "BOB", "Alexander", "tom", "AMANDA"]

long_names = [
    name.upper()
    for name in names
    if len(name) > 4
]

print(long_names)
```

输出：

```text
['ALICE', 'ALEXANDER', 'AMANDA']
```

---

## 6. 处理由 Dictionary 组成的 List

实际项目中，经常会遇到 List 内包含多个 Dictionary 的情况。

### 示例 1：筛选及格学生，只提取姓名

```python
students = [
    {"name": "Alice", "score": 85},
    {"name": "Bob", "score": 55},
    {"name": "Charlie", "score": 92},
    {"name": "David", "score": 48}
]

passed_students = [
    student["name"]
    for student in students
    if student["score"] >= 60
]

print(passed_students)
```

输出：

```text
['Alice', 'Charlie']
```

### 示例 2：筛选价格低于 200 的商品

```python
products = [
    {"name": "Keyboard", "price": 150},
    {"name": "Mouse", "price": 80},
    {"name": "Monitor", "price": 600},
    {"name": "Headset", "price": 120},
    {"name": "USB Cable", "price": 20}
]

cheap_products = [
    product["name"]
    for product in products
    if product["price"] < 200
]

print(cheap_products)
```

输出：

```text
['Keyboard', 'Mouse', 'Headset', 'USB Cable']
```

重点：可以通过 `student["score"]` 或 `product["price"]` 读取 Dictionary 内的 Value。

---

## 7. Set Comprehension（集合推导式）

Set Comprehension 用来创建新的 Set。

**语法：**

```python
{expression for item in iterable if condition}
```

Set 的特点：

- 不允许重复元素。
- 不保证元素显示顺序。
- 自动去除重复值。

### 示例

```python
numbers = [1, 2, 2, 3, 4, 4, 5]

unique_numbers = {
    number for number in numbers
    if number > 2
}

print(unique_numbers)
```

输出：

```text
{3, 4, 5}
```

原本 List 中有重复的数字，但 Set 会自动去除重复值。

---

## 8. Dictionary Comprehension（字典推导式）

Dictionary Comprehension 可以快速创建新的 Dictionary。

**基本语法：**

```python
{key: value for item in iterable}
```

加入筛选条件：

```python
{key: value for item in iterable if condition}
```

注意：Dictionary 必须使用 `key: value`，中间使用冒号 `:` 分隔。

### 示例 1：建立商品库存 Dictionary

```python
products = [
    {"name": "Keyboard", "stock": 10},
    {"name": "Mouse", "stock": 25},
    {"name": "Monitor", "stock": 5}
]

stock_dictionary = {
    product["name"]: product["stock"]
    for product in products
}

print(stock_dictionary)
```

输出：

```text
{
    'Keyboard': 10,
    'Mouse': 25,
    'Monitor': 5
}
```

### 示例 2：筛选库存大于等于 5 的商品

```python
available_stock = {
    product["name"]: product["stock"]
    for product in products
    if product["stock"] >= 5
}

print(available_stock)
```

### 示例 3：计算商品折扣价格

只保留原价小于 200 的商品，折扣为 10%。

```python
products = [
    {"name": "Keyboard", "price": 150},
    {"name": "Mouse", "price": 80},
    {"name": "Monitor", "price": 600},
    {"name": "Headset", "price": 120},
    {"name": "USB Cable", "price": 20}
]

discount_prices = {
    product["name"]: product["price"] * 0.9
    for product in products
    if product["price"] < 200
}

print(discount_prices)
```

输出：

```text
{
    'Keyboard': 135.0,
    'Mouse': 72.0,
    'Headset': 108.0,
    'USB Cable': 18.0
}
```

---

## 9. 三种推导式的区别

| 类型 | 语法 | 返回结果 |
|---|---|---|
| List | `[expression for x in data]` | List |
| Set | `{expression for x in data}` | Set |
| Dictionary | `{key: value for x in data}` | Dictionary |

### List

- 保留顺序。
- 允许重复值。
- 使用 `[]`。

### Set

- 自动去除重复值。
- 不保证显示顺序。
- 使用 `{}`。

### Dictionary

- 使用 Key 和 Value 建立对应关系。
- Key 必须唯一。
- 使用 `{key: value}`。

---

## 10. Generator Expression（生成器表达式）

额外注意：

```python
(x * 2 for x in numbers)
```

这是 Generator Expression，不是 List Comprehension。

与 List Comprehension 的区别：

```python
# List Comprehension
result = [x * 2 for x in numbers]

# Generator Expression
result = (x * 2 for x in numbers)
```

- List Comprehension 会立即建立完整的 List。
- Generator Expression 会逐个产生结果，不会立即建立完整的 List。
- Generator 通常更适合处理大量数据。

---

## 11. 常见错误

### 错误 1：混淆 `<` 和 `<=`

```python
price < 100
```

小于 100，不包含 100。

```python
price <= 100
```

小于或等于 100，包含 100。

### 错误 2：混淆筛选 if 和 if-else

筛选：

```python
[x for x in numbers if x > 5]
```

只保留大于 5 的元素。

条件转换：

```python
["Big" if x >= 3 else "Small" for x in numbers]
```

每个元素都会产生一个结果。

### 错误 3：想建立 Dictionary，却只写一个表达式

错误：

```python
{
    product["price"] * 0.9
    for product in products
}
```

这是 Set Comprehension。

正确：

```python
{
    product["name"]: product["price"] * 0.9
    for product in products
}
```

### 错误 4：使用内置类型名称作为变量名

不建议：

```python
list = [1, 2, 3]
dict = {"name": "Alex"}
```

因为会覆盖 Python 内置的 `list()` 和 `dict()`。

建议使用：

```python
numbers = [1, 2, 3]
student = {"name": "Alex"}
```

---

## 12. 学习重点总结

1. List Comprehension：快速建立 List。
2. `if`：筛选符合条件的元素。
3. `if-else`：根据条件转换元素。
4. Set Comprehension：快速建立不重复的 Set。
5. Dictionary Comprehension：快速建立 Key-Value 对应关系。
6. Generator Expression：逐个产生数据，适合大量数据处理。

**核心原则：** 先理解普通 `for` Loop，再使用 Comprehension 简化代码。
